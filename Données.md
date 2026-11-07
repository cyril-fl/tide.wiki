# Données

La base est PostgreSQL, le schéma est créé par le programme Go au démarrage (modèles dans `notes-go/app/shared/domain/`). Cette page suit la v0.20.1.

```mermaid
erDiagram
    users ||--o{ sessions : "se connecte"
    users ||--o{ items : "possède"
    users ||--o{ tags : "possède"
    items ||--o{ items : "parent_id"
    items ||--o| metadata_notes : "note"
    items ||--o| metadata_folders : "dossier"
    metadata_notes ||--o{ notes_on_tags : ""
    tags ||--o{ notes_on_tags : ""
    metadata_notes ||--o{ notes_on_links : "source_id"
    metadata_notes ||--o{ notes_on_links : "target_id"

    users {
        uuid id PK
        text name "unique, sans casse"
        text password_hash
        text locale "fr | en"
        text theme "notes, dracula..."
        text color_mode "system | light | dark"
        text view "list | grid"
        int trash_retention_days "0 = jamais"
        timestamp created_at
    }
    sessions {
        uuid id PK
        uuid user_id FK
        text token_hash "unique"
        timestamp created_at
        timestamp expires_at
    }
    items {
        uuid id PK
        uuid user_id FK
        uuid parent_id FK "NULL = racine"
        text kind "note | folder"
        text title "NULL = note sans titre"
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "NULL = hors corbeille"
    }
    metadata_notes {
        uuid item_id PK
        text content "markdown"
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
        text value "unique par compte, sans casse"
    }
    notes_on_tags {
        uuid tag_id PK
        uuid note_id PK
    }
    notes_on_links {
        uuid source_id PK
        uuid target_id PK
    }
```

## Tables

| Table | Rôle |
|---|---|
| `users` | Les comptes et leurs réglages (v0.17.0 ; langue en v0.18.0, autres réglages en v0.19.0). |
| `sessions` | Une connexion par appareil. Le client garde le jeton, la base seulement son empreinte. |
| `items` | Notes et dossiers dans un même arbre, par `parent_id`. Une suppression remplit `deleted_at` : l'élément est dans la corbeille. |
| `metadata_notes` | Le contenu d'une note et son épinglage. Le titre, lui, est dans `items` et se lit dans le contenu. |
| `metadata_folders` | Le favori d'un dossier. |
| `tags` | Les tags d'un compte, tirés des `#mots` des notes. |
| `notes_on_tags` | Quelle note porte quel tag. |
| `notes_on_links` | Les `[[liens]]` résolus : la note `source_id` pointe vers la note `target_id`. |

## Règles tenues par la base

- Un nom de compte est unique, majuscules ou non.
- Un tag est unique dans un compte, majuscules ou non.
- Deux dossiers d'un même dossier ne portent pas le même nom, majuscules ou non (`Projets` et `projets` se heurtent). Les dossiers en corbeille ne comptent pas.
- Toutes les lectures filtrent par `user_id` : un compte ne voit jamais les données d'un autre.
