# CLAUDE.md — Spatule 🥄

## Résumé du projet

**Spatule** est un logiciel web de gestion de commandes de gâteaux et pâtisseries pour **Maison Rolland** (Pâtisserie Rolland Inc.), une pâtisserie québécoise opérant plusieurs succursales. Il remplace les bons de commande papier actuels par un système numérique centralisé.

Le système permet aux commis en succursale et au personnel du labo (pour les commandes téléphoniques) de créer des commandes, d'indiquer quels produits doivent être préparés et expédiés par le laboratoire central de production (via **Marketman**), et de suivre l'ensemble des commandes par succursale. Spatule envoie automatiquement un courriel de confirmation à la création de chaque commande et crée les commandes nécessaires dans Marketman pour les produits gérés par le labo.

**Entreprise** : Pâtisserie Rolland Inc.
- TPS : 104 092 556 RT0001
- TVQ : 1000 838 094 TQ0001
- Téléphone : (450) 449-3040
- Adresse : 1241 rue Gay-Lussac, Boucherville QC J4B 7K1

---

## Stack technologique

| Composant | Technologie | Justification |
|---|---|---|
| **Framework** | Next.js 14+ (App Router) | Full-stack TypeScript, SSR/SSG, API routes intégrées, excellent support Claude Code |
| **Langage** | TypeScript (strict mode) | Type safety, maintenabilité long terme |
| **ORM** | Prisma | Type-safe, migrations, introspection, excellent avec PostgreSQL |
| **Base de données** | PostgreSQL 16 | Robuste, transactionnel, performant pour 10 000+ commandes/an |
| **UI** | Tailwind CSS + shadcn/ui | Composants accessibles, design system cohérent, responsive |
| **Email** | Brevo (Sendinblue) SMTP/API | Service d'envoi de courriel transactionnel |
| **Validation** | Zod | Validation de schémas TypeScript-first |
| **Auth (gestionnaire)** | NextAuth.js (simple credentials) | Authentification légère pour le rôle gestionnaire |
| **Conteneurisation** | Docker + Docker Compose | Déploiement reproductible sur VPS ou homelab |
| **Réseau** | Tailscale | Accès réseau privé — sécurité périmétrique |

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    TAILSCALE NETWORK                 │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │ Tablette │  │ Tablette │  │ Tablette │  (commis) │
│  │ St-Charl │  │ Valmont  │  │  Métro   │          │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘          │
│       └──────────────┼──────────────┘                │
│                      ▼                               │
│         ┌────────────────────────┐                   │
│         │   Spatule (Next.js)    │                   │
│         │   ┌────────────────┐   │                   │
│         │   │  Frontend      │   │                   │
│         │   │  (React/SSR)   │   │                   │
│         │   ├────────────────┤   │                   │
│         │   │  API Routes    │   │                   │
│         │   │  /api/*        │   │                   │
│         │   ├────────────────┤   │                   │
│         │   │  Services      │   │                   │
│         │   │  - Marketman   │   │                   │
│         │   │  - Brevo       │   │                   │
│         │   │  - Sync        │   │                   │
│         │   └────────────────┘   │                   │
│         └───────────┬────────────┘                   │
│                     ▼                                │
│         ┌────────────────────────┐                   │
│         │     PostgreSQL 16      │                   │
│         └────────────────────────┘                   │
└─────────────────────────────────────────────────────┘
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
   ┌────────────┐ ┌────────┐ ┌──────────────┐
   │ Marketman  │ │ Brevo  │ │ WooCommerce  │
   │ API v3     │ │ SMTP   │ │ (Phase 2)    │
   └────────────┘ └────────┘ └──────────────┘
```

### Docker Compose

Le projet utilise Docker Compose avec les services suivants :
- `spatule` : Application Next.js (port 3000)
- `db` : PostgreSQL 16 (port 5432, volume persistant)

---

## Base de données — Schéma Prisma

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ═══════════════════════════════════════════
// Catalogue de produits (synchronisé depuis Marketman)
// ═══════════════════════════════════════════

model Product {
  id                  String        @id @default(cuid())
  marketmanId         String        @unique  // ID du produit dans Marketman
  name                String
  price               Decimal       @db.Decimal(10, 2)
  category            String?
  isActive            Boolean       @default(true)
  lastSyncedAt        DateTime      @default(now())
  createdAt           DateTime      @default(now())
  updatedAt           DateTime      @updatedAt
  orderLines          OrderLine[]

  @@index([name])
  @@index([isActive])
}

// ═══════════════════════════════════════════
// Commandes
// ═══════════════════════════════════════════

enum OrderStatus {
  CREATED           // Commande créée dans Spatule
  SENT_TO_MARKETMAN // Commande envoyée à Marketman (si produits labo)
  PICKED_UP         // Commande récupérée par le client en succursale
  CANCELLED         // Commande annulée
}

enum OrderChannel {
  STORE             // Commande prise en succursale (au comptoir)
  LAB               // Commande prise par téléphone au labo
  WEB               // Commande en ligne via WooCommerce (Phase 2)
}

model Order {
  id                  String        @id @default(cuid())
  orderNumber         Int           @default(autoincrement()) // Numéro séquentiel
  storeId             String        // Clé de la succursale (config)
  status              OrderStatus   @default(CREATED)
  channel             OrderChannel  @default(STORE) // Canal de prise de commande

  // Client
  customerFirstName   String        // Prénom du client
  customerLastName    String        // Nom de famille du client
  customerPhone       String?       // Téléphone
  customerEmail       String?       // Courriel (optionnel, pour CRM Phase 2)

  // Commis
  soldBy              String        // "Vendu par" — nom du commis (texte libre, obligatoire)

  // Dates
  pickupDate          DateTime      // Date de récupération prévue
  pickupTime          String?       // Heure de récupération (texte, ex: "14h00")
  pickupDayOfWeek     String?       // Jour de la semaine (ex: "Samedi")
  createdAt           DateTime      @default(now()) // Date de création technique

  // Paiement
  amountPaid          Decimal?      @db.Decimal(10, 2) // Acompte/montant payé (optionnel)

  // Commentaire (texte à inscrire sur le gâteau, instructions décor, etc.)
  comment             String?

  // Envoi copie au client
  sendCopyToClient    Boolean       @default(false)

  // Intégration Marketman
  marketmanOrderId    String?       // Numéro de commande Marketman (si applicable)
  marketmanOrderRef   String?       // Référence visible de la commande MM

  // Annulation
  cancelledAt         DateTime?
  cancelledReason     String?

  // Récupération
  pickedUpAt          DateTime?
  pickedUpBy          String?       // Nom du commis qui a remis la commande

  // Duplicata
  duplicatedFromId    String?
  duplicatedFrom      Order?        @relation("OrderDuplicate", fields: [duplicatedFromId], references: [id])
  duplicates          Order[]       @relation("OrderDuplicate")

  // Lignes de commande
  lines               OrderLine[]

  // Notes
  notes               String?

  @@index([storeId])
  @@index([status])
  @@index([channel])
  @@index([pickupDate])
  @@index([orderNumber])
  @@index([customerEmail])
  @@index([createdAt])
}

model OrderLine {
  id                  String        @id @default(cuid())
  orderId             String
  order               Order         @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId           String
  product             Product       @relation(fields: [productId], references: [id])
  quantity            Int
  unitPrice           Decimal       @db.Decimal(10, 2) // Prix au moment de la commande
  description         String?       // Description additionnelle / personnalisation
  isLabOrder          Boolean       @default(false) // Doit être envoyé par le labo?

  @@index([orderId])
}
```

---

## Configuration des succursales

Les succursales sont définies dans un fichier de configuration (`config/stores.ts`) et non en base de données, car elles changent rarement.

```typescript
// config/stores.ts
export interface Store {
  id: string;
  name: string;
  shortName: string;
  address: string;
  city: string;
  marketmanBuyerGuid?: string; // GUID Marketman pour cette succursale
  notificationEmail: string;   // Email pour recevoir les commandes
}

export const STORES: Store[] = [
  {
    id: "st-charles",
    name: "St-Charles",
    shortName: "St-Charles",
    address: "170 rue St-Charles Ouest",
    city: "Longueuil",
    marketmanBuyerGuid: "", // À remplir avec le GUID Marketman
    notificationEmail: "",  // À configurer
  },
  {
    id: "valmont",
    name: "Valmont",
    shortName: "Valmont",
    address: "504 rue Albanel",
    city: "Boucherville",
    marketmanBuyerGuid: "",
    notificationEmail: "",
  },
  {
    id: "metro",
    name: "Métro",
    shortName: "Métro",
    address: "150 Pl. Charles-Le Moyne",
    city: "Longueuil",
    marketmanBuyerGuid: "",
    notificationEmail: "",
  },
  {
    id: "mayrand",
    name: "Mayrand",
    shortName: "Mayrand",
    address: "2151 Boul. Lapinière",
    city: "Brossard",
    marketmanBuyerGuid: "",
    notificationEmail: "",
  },
];
```

---

## Variables d'environnement

```env
# Base de données
DATABASE_URL=postgresql://spatule:password@db:5432/spatule

# Marketman API v3
MARKETMAN_API_KEY=
MARKETMAN_API_PASSWORD=
MARKETMAN_BASE_URL=https://api.marketman.com

# Brevo (email)
BREVO_SMTP_HOST=smtp-relay.brevo.com
BREVO_SMTP_PORT=587
BREVO_SMTP_USER=
BREVO_SMTP_PASSWORD=
BREVO_FROM_EMAIL=commandes@maisonrolland.com
BREVO_FROM_NAME=Maison Rolland - Spatule

# Brevo SMS (pour copie client, optionnel)
BREVO_SMS_API_KEY=
BREVO_SMS_SENDER=MRolland

# Application
NEXT_PUBLIC_APP_NAME=Spatule
NEXTAUTH_SECRET=          # Pour l'auth gestionnaire
NEXTAUTH_URL=http://localhost:3000

# Sync
PRODUCT_SYNC_CRON=0 */4 * * *  # Sync toutes les 4 heures

# TierPeak CRM (Phase 2)
# TIERPEAK_PRIVATE_TOKEN=       # Private Integration token depuis TierPeak
```

---

## Phase 1 — MVP (Fonctionnalités détaillées)

### 1.1 — Catalogue de produits

**Source de vérité** : Marketman

**Synchronisation** :
- Endpoint : `GET /api/sync/products` (déclenchement manuel via bouton admin)
- Job CRON optionnel (configurable via variable d'env) pour sync automatique
- Lors de la sync, les produits sont créés ou mis à jour dans la table `Product`
- Les produits supprimés dans Marketman sont marqués `isActive = false` (soft delete)
- Chaque sync met à jour le champ `lastSyncedAt`

**API Marketman à utiliser** :
- Auth : `POST /v3/buyers/auth/GetToken` avec APIKey + APIPassword → accessToken
- Produits : Utiliser l'endpoint Buyer approprié pour lister les items/menu items (consulter la doc Postman : https://api-doc.marketman.com/)
- Le token a une durée de vie limitée — implémenter un mécanisme de refresh/cache

**Interface** :
- Page `/admin/products` accessible au gestionnaire
- Liste des produits avec recherche/filtre
- Bouton "Synchroniser maintenant"
- Affichage de la date de dernière synchronisation

### 1.2 — Création de commande

**Page** : `/orders/new` (ou `/` si c'est la page principale)

**Interface — reproduire le bon de commande papier** :

L'interface doit reprendre tous les champs du bon de commande papier actuel :

1. **Sélection de la succursale** : Cases cliquables (comme les checkboxes du bon papier) pour sélectionner la succursale de récupération de la commande parmi les 4 succursales configurées.

2. **Canal de commande** : Sélecteur indiquant par quel canal la commande est prise :
   - `Succursale` (défaut) — commande prise au comptoir en succursale
   - `Labo` — commande prise par téléphone au laboratoire de production
   - `Web` — commande en ligne (Phase 2, lecture seule / import automatique)
   
   Le canal est un badge visuel sur la commande dans les listes et permet de filtrer. Le labo utilise Spatule pour la prise de commande téléphonique : il sélectionne le canal "Labo" et choisit la succursale de récupération comme pour toute commande.

3. **Informations client** :
   - `Prénom` — **obligatoire**
   - `Nom de famille` — **obligatoire**
   - `Téléphone` — optionnel
   - `Courriel` — optionnel (nouveau champ, absent du bon papier, pour future intégration CRM)
   - `Envoyer une copie au client` — checkbox optionnelle : si cochée et qu'un courriel ou un numéro de téléphone est fourni, une copie de la confirmation de commande est envoyée au client (courriel et/ou SMS selon les coordonnées disponibles)

4. **Informations commande** :
   - `Jour de la semaine` — auto-calculé à partir de la date de récupération
   - `Date` — date de **récupération** prévue — **obligatoire** (date picker)
   - `Heure` — heure de récupération prévue — optionnel
   - `Vendu par` — nom du commis — **obligatoire** (champ texte libre)

5. **Lignes de commande** (tableau dynamique) :
   - `QTÉ` — quantité (numérique, obligatoire)
   - `DESCRIPTION` — sélection du produit (dropdown/autocomplete depuis le catalogue Marketman synchronisé) + champ texte libre pour notes/personnalisation
   - `PRIX` — prix unitaire (auto-rempli depuis le catalogue, non modifiable)
   - `LABO` — checkbox : cocher si le produit doit être envoyé/produit par le laboratoire. **Ce flag est variable** — même un produit qui est habituellement fait au labo peut être pris en stock local. C'est à la discrétion du commis.
   - Bouton pour ajouter/retirer des lignes

6. **Pied de commande** :
   - `Total dû` — calculé automatiquement (somme des QTÉ × PRIX)
   - `Montant payé` — champ numérique optionnel (acompte ou paiement complet)
   - `Commentaire` — champ texte libre pour inscrire des détails importants liés à la commande, par exemple le texte à inscrire sur un gâteau ou sur une tablette de chocolat, des instructions de décoration, etc. Ce champ est distinct des notes par ligne de produit.
   - `Notes` — champ texte libre pour instructions spéciales générales

7. **Validation et soumission** :
   - Bouton "Créer la commande"
   - Confirmation avant soumission (modal récapitulatif)
   - Après création : affichage du numéro de commande et redirection vers la vue de la commande

**Remarque allergies** : Afficher en pied de page le message standard :
> « MISE EN GARDE SUR LES ALLERGIES : Tous nos produits sont susceptibles de contenir ou d'avoir été mis en contact avec du gluten, des noix, des arachides ou des œufs. »

### 1.3 — Intégration Marketman (création de commande labo)

Lorsqu'une commande Spatule est créée et contient **au moins une ligne avec `isLabOrder = true`** :

1. Spatule crée une commande dans Marketman via l'API v3
2. Seules les lignes marquées "LABO" sont incluses dans la commande Marketman
3. La commande Marketman est associée au bon `BuyerGuid` correspondant à la succursale de récupération
4. Le **champ commentaire de la commande Marketman** doit contenir les informations suivantes, formatées lisiblement :
   - Prénom et nom du client
   - Numéro de téléphone
   - Adresse courriel
   - Date et heure de récupération prévues
   - Numéro de commande Spatule (pour traçabilité)
   - Contenu du champ commentaire de Spatule (texte à inscrire sur le gâteau, etc.)
5. Le numéro/référence de la commande Marketman retourné par l'API est stocké dans `marketmanOrderId` et `marketmanOrderRef`
6. Le statut de la commande Spatule passe à `SENT_TO_MARKETMAN`
7. Si aucune ligne n'est marquée LABO, le statut reste `CREATED`

**Gestion d'erreur** :
- Si l'appel Marketman échoue, la commande Spatule est quand même créée avec statut `CREATED`
- Un flag d'erreur est affiché pour que le gestionnaire puisse relancer manuellement
- Log de l'erreur pour diagnostic

**API Marketman — Endpoints clés à explorer** :
- Auth : `POST /v3/buyers/auth/GetToken`
- Créer une commande / purchase order : consulter la documentation Postman (la doc est principalement dans la collection Postman : https://www.postman.com/marketmanapi/marketmanapi-s-public-workspace/collection/ha0kn6v/marketman-api-v3)
- Annuler une commande : endpoint correspondant dans la Buyer API

> **IMPORTANT pour le développeur** : La documentation Marketman API v3 est principalement disponible dans leur collection Postman. Il faudra l'explorer pour identifier les endpoints exacts de création et annulation de commandes. L'auth utilise APIKey + APIPassword pour obtenir un accessToken. Chaque succursale correspond à un BuyerGuid dans Marketman.

### 1.4 — Liste des commandes

**Page** : `/orders` (page principale)

**Fonctionnalités** :
- Vue par défaut : commandes de la succursale sélectionnée, triées par date de récupération (prochaines en premier)
- **Sélecteur de succursale** proéminent en haut de page (identique au sélecteur du bon papier — les 4 succursales + "Toutes")
- Filtres : par statut, par canal, par date de récupération (range), recherche par nom de client ou numéro de commande
- Chaque ligne affiche : numéro, client (prénom + nom), date de récupération, nombre de produits, total, statut, **canal** (badge : Succursale / Labo / Web), indication si des produits labo, numéro Marketman le cas échéant
- Clic sur une commande → page détail

**Page détail** : `/orders/[id]`
- Affichage complet de la commande (tous les champs du formulaire)
- Les lignes LABO sont visuellement distinctes (badge, couleur, icône)
- Numéro de commande Marketman visible et cliquable si applicable
- Actions disponibles : **Dupliquer**, **Annuler**, **Marquer comme récupérée** (si statut le permet)

### 1.5 — Annulation de commande

**Procédure** (volontairement contraignante pour éviter les erreurs) :
1. L'utilisateur clique sur "Annuler la commande"
2. Un modal s'ouvre demandant une raison d'annulation
3. L'utilisateur doit taper le mot **"ANNULER"** dans un champ de confirmation
4. Après validation :
   - Le statut passe à `CANCELLED`
   - `cancelledAt` est renseigné
   - Si une commande Marketman existe (`marketmanOrderId`), elle est **annulée via l'API Marketman**
   - La commande reste visible dans la liste (grisée) mais ne peut plus être modifiée

### 1.6 — Duplication de commande

- Bouton "Dupliquer" sur la page détail d'une commande
- Crée une nouvelle commande pré-remplie avec toutes les informations de la commande source
- Le champ `duplicatedFromId` référence la commande originale
- L'utilisateur peut modifier les champs avant de soumettre (notamment la date de récupération)
- Le numéro de commande est nouveau (auto-incrémenté)

### 1.7 — Envoi de courriel à la création

À chaque création de commande, un courriel est envoyé via **Brevo SMTP** à l'adresse configurée pour la succursale (`notificationEmail` dans la config).

**Copie au client** : Si la case `Envoyer une copie au client` est cochée lors de la prise de commande :
- Si un courriel client est fourni → une copie du courriel de confirmation est envoyée au client
- Si un numéro de téléphone est fourni (et pas de courriel) → un SMS récapitulatif est envoyé (via Brevo SMS ou service configurable)
- Si les deux sont fournis → courriel + SMS

**Contenu du courriel** (template HTML) :
- En-tête : Logo Maison Rolland + "Confirmation de commande"
- Numéro de commande Spatule
- Numéro de commande Marketman (si applicable, sinon ne pas afficher)
- Canal de commande (Succursale / Labo / Web)
- Succursale de récupération (nom + adresse)
- Informations client : prénom, nom, téléphone, courriel
- Vendu par : nom du commis
- Date et heure de récupération
- Tableau des produits : QTÉ, Description, Prix, LABO (oui/non)
- **Commentaire** (si renseigné) — texte à inscrire sur le gâteau, instructions, etc.
- Total dû
- Montant payé (si renseigné)
- Notes (si renseignées)
- Pied de page : mention allergies + coordonnées entreprise

### 1.8 — Authentification et autorisations

**Modèle de sécurité** :
- L'application est accessible uniquement via le réseau **Tailscale** dédié à la pâtisserie
- Tailscale constitue la couche de sécurité périmétrique principale
- Les dispositifs autorisés sont gérés par Hugo dans l'admin Tailscale

**Deux niveaux d'accès** :

| Rôle | Accès | Auth requise |
|---|---|---|
| **Commis** (par défaut) | Créer des commandes, voir la liste, annuler, dupliquer | Aucune — accès direct via Tailscale |
| **Gestionnaire** | Tout le commis + Dashboard, rapports, sync produits, configuration | Login avec mot de passe (NextAuth credentials) |

- La page `/admin/*` est protégée par authentification
- Un seul compte gestionnaire suffit pour commencer (configurable via variable d'env ou seed de base de données)

### 1.9 — Vue "Commandes du jour"

**Page** : `/orders/today` (ou onglet/filtre sur `/orders`)

C'est la **vue principale des commis sur tablette** — ce qu'ils voient en ouvrant Spatule le matin.

**Fonctionnalités** :
- Affiche toutes les commandes dont la **date de récupération est aujourd'hui** pour la succursale sélectionnée
- Tri par heure de récupération prévue (les plus tôt en premier)
- Chaque carte/ligne affiche : numéro, nom du client (prénom + nom), heure de récupération, nombre de produits, indication LABO, canal (badge), statut
- **Code couleur visuel** des statuts :
  - En attente (CREATED / SENT_TO_MARKETMAN) : fond clair, bien visible
  - Récupérée (PICKED_UP) : fond vert/grisé, visuellement "complétée"
  - Annulée (CANCELLED) : grisée, barrée
- **Bouton rapide "Récupérée"** directement sur chaque ligne pour marquer une commande comme récupérée sans entrer dans le détail (voir 1.10)
- Compteur en haut : "X commandes restantes aujourd'hui" (excluant les récupérées et annulées)
- Refresh automatique ou pull-to-refresh pour que les nouvelles commandes apparaissent sans recharger la page

**Navigation** : Cette vue devrait être le point d'entrée par défaut pour les commis (page d'accueil `/`).

### 1.10 — Marquage de récupération ("Commande récupérée")

Permet aux commis d'indiquer qu'un client est passé chercher sa commande.

**Déclenchement** :
- Bouton "Récupérée" sur la vue du jour (1.9) — action rapide en un tap
- Bouton "Marquer comme récupérée" sur la page détail d'une commande

**Comportement** :
- Clic sur le bouton → confirmation rapide (pas de procédure lourde comme l'annulation, juste un tap de confirmation)
- Le statut passe à `PICKED_UP`
- `pickedUpAt` est renseigné avec l'heure actuelle
- `pickedUpBy` est optionnellement renseigné (champ texte rapide, pré-rempli si possible)
- La commande reste visible dans la vue du jour mais passe en style "complétée"
- **Action réversible** : un bouton discret permet de remettre le statut précédent en cas d'erreur (pas besoin de procédure contraignante)

**Restrictions** :
- Seules les commandes avec statut `CREATED` ou `SENT_TO_MARKETMAN` peuvent être marquées comme récupérées
- Une commande annulée ne peut pas être marquée comme récupérée

**Endpoint API** : `POST /api/orders/[id]/pickup`

### 1.11 — Interface utilisateur — Principes de design

**Contexte d'utilisation** : tablette, environnement de vente au comptoir, besoin de rapidité

- **Mobile-first / Tablet-first** : L'interface doit être parfaitement fonctionnelle sur tablette (10")
- **Touch-friendly** : boutons et zones de clic suffisamment grandes
- **Rapide** : la création de commande doit prendre moins de 2 minutes
- **Claire** : typographie lisible, contrastes forts, statuts visuellement distincts
- **Branding** : utiliser les couleurs et l'identité de Maison Rolland (noir/blanc/élégant, voir le bon de commande papier)
- **Langue** : interface entièrement en **français**

---

## Phase 2 — Évolutions futures

> Ces fonctionnalités ne sont pas à développer dans le MVP mais l'architecture doit les accommoder.

### 2.1 — Dashboard et rapports gestionnaire

- Nombre de commandes par période (jour/semaine/mois)
- Répartition par succursale
- Produits les plus commandés
- Commandes labo vs stock local
- Vues croisées dynamiques (succursale × période × statut)
- Export CSV/PDF

### 2.2 — Intégration WooCommerce

- Les commandes WooCommerce sont livrées directement par le labo (toutes les lignes sont LABO)
- Exercice de matching entre les noms de produits WooCommerce et les items Marketman
- Les commandes importées de WooCommerce sont identifiées par un tag/badge visuel "Commande en ligne" (`channel = WEB`)
- Webhook WooCommerce ou polling régulier pour importer les nouvelles commandes

### 2.3 — Intégration CRM TierPeak (LeadConnector)

- TierPeak est basé sur **LeadConnector / GoHighLevel**
- L'intégration utilise le mécanisme **Private Integrations** de LeadConnector :
  - Hugo crée une Private Integration dans TierPeak (Settings → Other Settings → Private Integrations)
  - Nom : "Spatule", scope requis : **Contacts** (read/write)
  - Un token statique est généré (ne nécessite pas de refresh automatique, rotation manuelle recommandée tous les 90 jours)
- **API endpoint** : `https://services.leadconnectorhq.com`
- **Documentation API** : https://highlevel.stoplight.io/docs/integrations
- **Auth** : Header `Authorization: <PRIVATE_INTEGRATION_TOKEN>` + Header `Version: 2021-07-28`
- **Fonctionnalité** : Créer ou mettre à jour un contact dans TierPeak lors de la création d'une commande si un courriel client est fourni
- Clé unique : adresse courriel du client
- Données synchronisées : prénom, nom de famille, téléphone, courriel
- Exemple d'appel :
  ```bash
  curl --request POST \
    --url https://services.leadconnectorhq.com/contacts/ \
    --header 'Authorization: <TOKEN>' \
    --header 'Content-Type: application/json' \
    --header 'Version: 2021-07-28' \
    --data '{"email": "client@example.com", "firstName": "Jean", "lastName": "Tremblay", "phone": "+15141234567"}'
  ```
- **Variable d'env** : `TIERPEAK_PRIVATE_TOKEN=`

### 2.4 — Rapports et exports avancés

- Impression d'une commande depuis l'interface (format similaire au bon papier)
- Export bulk des commandes
- Statistiques avancées

---

## Structure du projet

```
spatule/
├── CLAUDE.md                    # Ce fichier
├── README.md                    # Documentation utilisateur et développeur
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── package.json
├── tsconfig.json
├── next.config.ts
├── tailwind.config.ts
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts                  # Seed: compte gestionnaire + données test
├── public/
│   └── logo.png                 # Logo Maison Rolland
├── src/
│   ├── app/
│   │   ├── layout.tsx           # Layout principal (nav, footer)
│   │   ├── page.tsx             # Redirect vers /orders/today
│   │   ├── orders/
│   │   │   ├── page.tsx         # Liste des commandes
│   │   │   ├── today/
│   │   │   │   └── page.tsx     # Vue "commandes du jour" (tablette)
│   │   │   ├── new/
│   │   │   │   └── page.tsx     # Formulaire de création
│   │   │   └── [id]/
│   │   │       └── page.tsx     # Détail d'une commande
│   │   ├── admin/
│   │   │   ├── layout.tsx       # Layout admin (protégé)
│   │   │   ├── page.tsx         # Dashboard (Phase 2, placeholder)
│   │   │   ├── products/
│   │   │   │   └── page.tsx     # Gestion catalogue
│   │   │   └── settings/
│   │   │       └── page.tsx     # Configuration (Phase 2)
│   │   └── api/
│   │       ├── auth/[...nextauth]/
│   │       │   └── route.ts
│   │       ├── orders/
│   │       │   ├── route.ts          # GET (list), POST (create)
│   │       │   ├── [id]/
│   │       │   │   ├── route.ts      # GET (detail)
│   │       │   │   ├── cancel/
│   │       │   │   │   └── route.ts  # POST (annuler)
│   │       │   │   ├── pickup/
│   │       │   │   │   └── route.ts  # POST (marquer récupérée)
│   │       │   │   └── duplicate/
│   │       │   │       └── route.ts  # POST (dupliquer)
│   │       ├── products/
│   │       │   └── route.ts          # GET (catalogue)
│   │       └── sync/
│   │           └── products/
│   │               └── route.ts      # POST (sync Marketman)
│   ├── components/
│   │   ├── ui/                  # Composants shadcn/ui
│   │   ├── orders/
│   │   │   ├── OrderForm.tsx
│   │   │   ├── OrderList.tsx
│   │   │   ├── OrderDetail.tsx
│   │   │   ├── OrderLineRow.tsx
│   │   │   ├── OrderDayView.tsx     # Vue commandes du jour
│   │   │   ├── PickupButton.tsx     # Bouton rapide "Récupérée"
│   │   │   ├── CancelDialog.tsx
│   │   │   └── StoreSelector.tsx
│   │   ├── products/
│   │   │   ├── ProductSearch.tsx
│   │   │   └── ProductList.tsx
│   │   └── layout/
│   │       ├── Header.tsx
│   │       ├── Footer.tsx
│   │       └── Navigation.tsx
│   ├── lib/
│   │   ├── prisma.ts            # Client Prisma singleton
│   │   ├── auth.ts              # Config NextAuth
│   │   ├── utils.ts             # Utilitaires généraux
│   │   └── validators/
│   │       ├── order.ts         # Schémas Zod pour les commandes
│   │       └── product.ts
│   ├── services/
│   │   ├── marketman/
│   │   │   ├── client.ts        # Client API Marketman (auth, token mgmt)
│   │   │   ├── products.ts      # Sync produits
│   │   │   ├── orders.ts        # Création/annulation commandes
│   │   │   └── types.ts         # Types Marketman
│   │   ├── email/
│   │   │   ├── sender.ts        # Service d'envoi Brevo
│   │   │   ├── sms.ts           # Service SMS Brevo (copie client)
│   │   │   └── templates/
│   │   │       └── orderConfirmation.ts  # Template HTML commande
│   │   └── orders/
│   │       ├── createOrder.ts   # Logique métier création
│   │       ├── cancelOrder.ts   # Logique métier annulation
│   │       └── duplicateOrder.ts
│   ├── config/
│   │   └── stores.ts            # Configuration des succursales
│   └── types/
│       └── index.ts             # Types globaux
├── tests/
│   ├── services/
│   └── api/
└── docs/
    ├── USER_GUIDE.md            # Guide utilisateur final (en français)
    ├── ADMIN_GUIDE.md           # Guide administrateur
    ├── API.md                   # Documentation API interne
    ├── DEPLOYMENT.md            # Guide de déploiement Docker
    └── MARKETMAN_INTEGRATION.md # Notes sur l'intégration Marketman
```

---

## Tâches de développement — Phase 1

### Ordre recommandé d'implémentation

#### Étape 1 : Fondations
- [ ] Initialiser le projet Next.js avec TypeScript, Tailwind, shadcn/ui
- [ ] Configurer Prisma + PostgreSQL + Docker Compose
- [ ] Créer le schéma Prisma et effectuer la migration initiale
- [ ] Créer le fichier de configuration des succursales
- [ ] Configurer les variables d'environnement (`.env.example`)
- [ ] Seed de base de données (compte admin + produits de test)

#### Étape 2 : Intégration Marketman — Catalogue
- [ ] Implémenter le client API Marketman (auth, gestion de token)
- [ ] Implémenter la synchronisation des produits (Marketman → PostgreSQL)
- [ ] Créer l'endpoint API `POST /api/sync/products`
- [ ] Créer la page admin de gestion du catalogue (`/admin/products`)
- [ ] Tests unitaires du service Marketman

#### Étape 3 : Création de commande
- [ ] Créer le composant `OrderForm` avec tous les champs
- [ ] Implémenter la recherche/autocomplete de produits
- [ ] Implémenter le tableau dynamique de lignes (ajout/suppression)
- [ ] Implémenter le calcul automatique du total
- [ ] Créer le schéma de validation Zod
- [ ] Créer l'endpoint API `POST /api/orders`
- [ ] Implémenter le service `createOrder` (logique métier)
- [ ] Tests

#### Étape 4 : Intégration Marketman — Commandes
- [ ] Implémenter la création de commande dans Marketman (lignes LABO uniquement)
- [ ] Gérer le mapping succursale → BuyerGuid
- [ ] Stocker le numéro de commande Marketman en retour
- [ ] Gérer les erreurs d'intégration (retry, fallback)
- [ ] Implémenter l'annulation de commande dans Marketman
- [ ] Tests

#### Étape 5 : Envoi de courriel et notifications client
- [ ] Configurer le service Brevo SMTP
- [ ] Créer le template HTML de confirmation de commande
- [ ] Intégrer l'envoi dans le flux de création de commande
- [ ] Implémenter l'envoi de copie au client (courriel) si la case est cochée
- [ ] Implémenter l'envoi de SMS au client via Brevo SMS API (si pas de courriel mais téléphone fourni)
- [ ] Tests

#### Étape 6 : Liste, vue du jour et détail des commandes
- [ ] Créer la page liste des commandes `/orders`
- [ ] Implémenter le sélecteur de succursale
- [ ] Implémenter les filtres et la recherche
- [ ] Créer la **vue "Commandes du jour"** `/orders/today` (page d'accueil commis)
- [ ] Afficher les commandes du jour triées par heure de récupération
- [ ] Code couleur par statut (en attente, récupérée, annulée)
- [ ] Compteur "X commandes restantes"
- [ ] Refresh automatique / pull-to-refresh
- [ ] Créer la page détail `/orders/[id]`
- [ ] Implémenter l'affichage visuel des lignes LABO
- [ ] Tests

#### Étape 7 : Annulation, duplication et récupération
- [ ] Implémenter le dialog d'annulation (avec confirmation "ANNULER")
- [ ] Créer l'endpoint `POST /api/orders/[id]/cancel`
- [ ] Intégrer l'annulation Marketman
- [ ] Implémenter la duplication de commande
- [ ] Créer l'endpoint `POST /api/orders/[id]/duplicate`
- [ ] Implémenter le **bouton "Récupérée"** (action rapide sur la vue du jour + page détail)
- [ ] Créer l'endpoint `POST /api/orders/[id]/pickup`
- [ ] Implémenter la réversibilité du marquage (remettre statut précédent)
- [ ] Tests

#### Étape 8 : Authentification gestionnaire
- [ ] Configurer NextAuth.js avec credentials provider
- [ ] Protéger les routes `/admin/*`
- [ ] Créer la page de login
- [ ] Créer un placeholder pour le dashboard admin

#### Étape 9 : Polish et documentation
- [ ] Responsive design — optimiser pour tablette
- [ ] Messages d'erreur en français
- [ ] Loading states et feedback utilisateur
- [ ] Rédiger `README.md`
- [ ] Rédiger `USER_GUIDE.md` (guide utilisateur en français)
- [ ] Rédiger `ADMIN_GUIDE.md`
- [ ] Rédiger `DEPLOYMENT.md`
- [ ] Rédiger `MARKETMAN_INTEGRATION.md`
- [ ] Finaliser le `docker-compose.yml` pour production

---

## Conventions de code

- **Langue du code** : anglais (variables, fonctions, commentaires techniques)
- **Langue de l'interface** : français (labels, messages, documentation utilisateur)
- **Formatage** : Prettier + ESLint (configuration standard Next.js)
- **Commits** : messages en anglais, format conventionnel (`feat:`, `fix:`, `docs:`, etc.)
- **Nommage** :
  - Composants React : PascalCase
  - Fichiers : camelCase (sauf composants)
  - Variables/fonctions : camelCase
  - Types/Interfaces : PascalCase
  - Constantes : UPPER_SNAKE_CASE
- **Tests** : Vitest pour les tests unitaires, testing-library pour les composants

---

## Notes importantes pour le développeur

1. **Marketman API** : La documentation est principalement dans une collection Postman (https://api-doc.marketman.com/). Il faudra explorer cette collection pour identifier les endpoints exacts. L'authentification utilise APIKey + APIPassword → Token. Chaque succursale a un BuyerGuid.

2. **Immutabilité des commandes** : Une commande créée ne peut JAMAIS être modifiée. Elle peut seulement être dupliquée (pour créer une nouvelle commande basée sur celle-ci) ou annulée.

3. **Le flag LABO est variable** : Ce n'est pas un attribut fixe du produit. C'est le commis qui décide à chaque ligne si le produit doit venir du labo ou être pris en stock local. Le même produit peut être LABO dans une commande et pas dans une autre.

4. **Sécurité** : Tailscale est la couche de sécurité principale. L'app ne sera pas exposée sur Internet. L'auth NextAuth est uniquement pour distinguer commis/gestionnaire.

5. **Performance** : Prévoir 10 000+ commandes/an avec ~2 lignes/commande. Indexer correctement. Pagination sur la liste des commandes.

6. **Robustesse** : C'est une application critique qui remplace les bons papier. Gérer les erreurs gracieusement, notamment les erreurs Marketman (l'app doit fonctionner même si Marketman est indisponible — la commande locale est créée quand même).

7. **Documentation** : Le système final doit être très bien documenté, tant sur le plan technique (architecture, API, intégrations) que sur le plan utilisateur (guide d'utilisation en français pour les commis).
