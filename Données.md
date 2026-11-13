# Données

La base est PostgreSQL, le schéma est créé par le programme Go au démarrage (modèles dans `notes-go/app/shared/domain/`). Cette page suit la v0.25.0.

```mermaid
erDiagram
    users ||--o{ sessions : "se connecte"
    users ||--o{ invites : "invite"
    users ||--o{ items : "possède"
    users ||--o{ tags : "possède"
    users ||--o{ files : "possède"
    items ||--o{ items : "parent_id"
    items ||--o| metadata_notes : "note"
    items ||--o| metadata_folders : "dossier"
    metadata_notes ||--o{ notes_on_tags : ""
    tags ||--o{ notes_on_tags : ""
    metadata_notes ||--o{ notes_on_links : "source_id"
    metadata_notes ||--o{ notes_on_links : "target_id"
    metadata_notes ||--o{ notes_on_files : ""
    metadata_notes ||--o{ note_versions : "versions"
    files ||--o{ notes_on_files : ""

    users {
        uuid id PK
        text name "unique, sans casse"
        text password_hash
        text data_key "clé des notes, chiffrée par NOTES_SECRET"
        text locale "fr | en"
        text theme "notes, dracula..."
        text color_mode "system | light | dark"
        text view "list | grid"
        text plan "base | pro, Standard ou Avancé"
        bool admin "crée, invite et supprime des comptes"
        int trash_retention_days "0 = jamais"
        uuid avatar "id d'un fichier, NULL = initiales"
        jsonb snippets "chiffrés"
        timestamp created_at
    }
    sessions {
        uuid id PK
        uuid user_id FK
        text token_hash "unique"
        timestamp created_at
        timestamp expires_at
    }
    invites {
        uuid id PK
        uuid user_id FK "l'admin qui invite"
        text token_hash "unique"
        text token "chiffré par la clé de l'admin, NULL pour les anciennes"
        timestamp created_at
        timestamp expires_at "7 jours"
        timestamp used_at "NULL = encore utilisable"
    }
    items {
        uuid id PK
        uuid user_id FK
        uuid parent_id FK "NULL = racine"
        text kind "note | folder"
        text title "chiffré, NULL = note sans titre"
        text title_hash "empreinte HMAC du titre"
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "NULL = hors corbeille"
    }
    metadata_notes {
        uuid item_id PK
        text content "markdown, chiffré"
        bool readonly
        bool pinned "épinglée"
    }
    metadata_folders {
        uuid item_id PK
        bool pinned "favori"
    }
    tags {
        uuid id PK
        uuid user_id FK
        text value "chiffré"
        text value_hash "empreinte HMAC, unique par compte"
    }
    notes_on_tags {
        uuid tag_id PK
        uuid note_id PK
    }
    notes_on_links {
        uuid source_id PK
        uuid target_id PK
    }
    files {
        uuid id PK
        uuid user_id FK
        text name "chiffré, NULL pour les plus anciennes"
        text content_type "image, pdf, zip, son, vidéo"
        bigint size
        timestamp created_at
        timestamp orphaned_at "plus citée depuis, NULL = citée"
    }
    notes_on_files {
        uuid note_id PK
        uuid file_id PK
    }
    note_versions {
        uuid id PK
        uuid item_id FK
        text content "markdown remplacé, chiffré"
        uuid file_ids "images citées, en clair"
        bool conflict "un texte refusé par un 409, gardé"
        timestamp created_at
    }
```

## Tables

| Table | Rôle |
|---|---|
| `users` | Les comptes et leurs réglages (v0.17.0 ; langue en v0.18.0, autres réglages en v0.19.0, avatar en v0.22.0, snippets en v0.24.0, clé de chiffrement en v0.25.0, mode Pro en v0.31.0, formule et admin en v0.59.0/v0.79.0). |
| `sessions` | Une connexion par appareil. Le client garde le jeton, la base seulement son empreinte. |
| `invites` | Les invitations d'un admin (v0.79.0) : un lien à usage unique, valable 7 jours. |
| `items` | Notes et dossiers dans un même arbre, par `parent_id`. Une suppression remplit `deleted_at` : l'élément est dans la corbeille. |
| `metadata_notes` | Le contenu d'une note, chiffré, et son épinglage. Le titre, lui, est dans `items` et se lit dans le contenu. |
| `metadata_folders` | Le favori d'un dossier. |
| `tags` | Les tags d'un compte, tirés des `#mots` des notes. |
| `notes_on_tags` | Quelle note porte quel tag. |
| `notes_on_links` | Les `[[liens]]` résolus : la note `source_id` pointe vers la note `target_id`. |
| `files` | Les images d'un compte (v0.21.0), et depuis la v0.66.0 les PDF, zips, sons et vidéos joints à une note. Le fichier lui-même est dans Silo, sous `<user_id>/<id>` ; l'app le lit par `GET /api/files/{id}`. |
| `note_versions` | Les anciens textes d'une note (v0.51.0) : une version par séance d'écriture, au moins une par heure, sans limite de nombre depuis la v0.59.0, chiffrés comme le contenu. Supprimés avec la note. |
| `notes_on_files` | Quelle note cite quel fichier. Un fichier que plus aucune note ne cite reçoit `orphaned_at`, et part après le délai de corbeille du compte. |

## Règles tenues par la base

- Un nom de compte est unique, majuscules ou non.
- Un tag est unique dans un compte, majuscules ou non.
- Deux dossiers d'un même dossier ne portent pas le même nom, majuscules ou non (`Projets` et `projets` se heurtent). Les dossiers en corbeille ne comptent pas.
- Toutes les lectures filtrent par `user_id` : un compte ne voit jamais les données d'un autre.

## Chiffrement

Depuis la v0.25.0, le texte des notes (`metadata_notes.content`) et les snippets (`users.snippets`) sont chiffrés en AES-256-GCM, par une clé propre à chaque compte. Cette clé est rangée dans `users.data_key`, chiffrée à son tour par le secret du serveur `NOTES_SECRET`. Depuis la v0.26.0, les titres (`items.title`, qui portent aussi les noms des dossiers), les tags (`tags.value`) et les images dans Silo le sont aussi.

Un nom chiffré ne se compare pas en SQL. La base garde donc une empreinte HMAC du nom en minuscules (`items.title_hash`, `tags.value_hash`), calculée avec une clé tirée de celle du compte. Les index uniques des tags et des noms de dossiers portent sur elle, et c'est par elle qu'on retrouve un tag ou la note d'un `[[lien]]`. Les chemins, les tris et la recherche se font dans l'API, après déchiffrement. Depuis la v0.28.0, les noms des images (`files.name`) aussi. Restent en clair : les dates et l'arborescence.
