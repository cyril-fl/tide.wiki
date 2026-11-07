# Versions

Les commandes de mise à niveau citées plus bas (`sync-tags`, `sync-titles`, `sync-links`, `sync-entities`) ont été retirées après la v0.17.0 : toutes les bases avaient été migrées.

## v0.26.0 : tout est chiffré, titres et tags compris (7 nov. 2026)

- Les titres des notes, les noms des dossiers et les tags sont chiffrés dans la base, et les images dans Silo, chacun par la clé de son compte.
- Pour retrouver un nom et le garder unique, la base garde une empreinte HMAC du nom en minuscules. Les chemins, les tris et la recherche se font dans l'API.
- Restent en clair : les noms des images, les dates et l'arborescence.
- Dans une note, la barre d'outils et le pied restent en place : seul le texte défile.
- La CI vérifie `swagger.yaml` et `api.d.ts`, puis lance les tests e2e. L'app passe de Node et pnpm à Bun.

## v0.25.0 : notes chiffrées (7 nov. 2026)

- Le texte des notes et les snippets sont chiffrés dans la base (AES-256-GCM). Chaque compte a sa propre clé, elle-même chiffrée par le secret du serveur `NOTES_SECRET`. Une base, une sauvegarde ou un disque volés restent illisibles sans ce secret.
- `notes rotate-secret` rechiffre les clés des comptes par un nouveau secret, sans toucher aux notes.
- Ne sont pas encore chiffrés : les titres, les tags, les noms de dossiers et les images. Voir le README de `notes-go` (Chiffrement).

## v0.24.0 : snippets (7 nov. 2026)

- Les **snippets** se créent dans les Réglages : du markdown nommé, dont les `#tags` deviennent ceux de la note où il arrive.
- `;;` dans une note propose les snippets et insère celui choisi au curseur.
- **T**, ou « Nouvelle note depuis un snippet » dans la palette, commence une note avec un snippet. Elle n'est créée qu'une fois qu'on y tape.

## v0.23.0 : attente après un mauvais mot de passe, avatar carré (7 nov. 2026)

- Après plusieurs mauvais mots de passe d'affilée, la connexion et le changement de mot de passe font attendre de plus en plus longtemps, comme un iPhone : rien jusqu'à 3 échecs, puis 30 s, 1 min, 5 min, 15 min, et 1 h dès 8.
- L'avatar est recadré en carré et réduit à 256 px avant l'envoi.
- `notes account purge` vide le compte connecté, une fois son nom tapé.

## v0.22.0 : page Compte, zone de danger (7 nov. 2026)

- L'avatar en bas de la barre latérale ouvre un menu : Compte, Réglages, Se déconnecter.
- Page **Compte** : l'avatar (une image, les initiales sans elle), le nom et le mot de passe. Changer le mot de passe déconnecte les autres appareils.
- **Zone de danger** dans les Réglages : supprime toutes les notes, dossiers, tags et images du compte, corbeille comprise. Le compte et ses réglages restent.
- `make purge` vide tous les comptes après une sauvegarde.

## v0.21.0 : images dans les notes, thèmes lisibles (7 nov. 2026)

- Coller ou glisser une image (PNG, JPEG, GIF, WebP, 20 Mo au plus) dans une note l'y insère. Elle est rangée dans Silo, un stockage S3 lancé par `make up`.
- Une image suit sa note dans la corbeille, et part avec elle quand la note est effacée pour de bon.
- L'export met les images dans `_files/`, l'import reprend celles qu'une note cite par un chemin relatif. `make backup` les sauvegarde aussi.
- Chaque thème atteint le contraste WCAG AA, en clair comme en sombre, et sa couleur se voit sur la ligne active et les dossiers. En mode clair, les pages restent blanches.

## v0.20.1 : liens tapés à la main (7 nov. 2026)

- Correction : un `[[lien]]` tapé à la main s'affiche relié dès que l'API l'a résolu, sans recharger la page.

## v0.20.0 : favoris depuis la CLI (7 nov. 2026)

- `notes edit folder <dossier> --pin` met un dossier en favori, `--unpin` l'en retire.

## v0.19.0 : thèmes, mode clair ou sombre, corbeille par compte (7 nov. 2026)

- Six thèmes de couleurs, choisis d'un clic sur leur miniature dans les Réglages : Notes, Dracula, Catppuccin, Nord, Gruvbox, Everforest. Voir [Thème](Thème).
- Le mode clair, sombre ou celui du système devient un réglage à part.
- Durée de conservation de la corbeille par compte : 7, 30, 90, 365 jours ou jamais. Le serveur purge chaque compte selon la sienne.
- Le thème, le mode, la vue (liste ou mosaïque) et la corbeille sont rangés sur le compte (`PATCH /api/me`) : ils suivent d'un appareil à l'autre.
- La CLI prend ses couleurs dans une seule palette, et affiche le markdown d'une note avec.

## v0.18.0 : français et anglais (7 nov. 2026)

- L'app existe en français et en anglais. La langue se choisit dans les Réglages et se range sur le compte (`PATCH /api/me`, `locale`).
- Icônes Reicon, celles de Lucide là où Reicon n'en a pas.

## v0.17.0 : comptes et connexion (7 nov. 2026)

- Chaque note, dossier et tag appartient à un compte ; un compte ne voit jamais ceux des autres.
- Comptes créés par la CLI (`notes user add`), connexion dans l'app (page de connexion, déconnexion dans Réglages) et dans la CLI (`notes login`).
- Mot de passe oublié : `notes reset-password <nom>` sur le serveur.
- Sur une base existante, le premier compte créé reprend toutes les notes.

## v0.16.0 : < > & enregistrés tels quels (7 nov. 2026)

- Correction ([#1](https://github.com/cyril-fl/notes/issues/1)) : l'éditeur enregistrait `<`, `>` et `&` sous forme d'entités HTML (`&lt;`, `&gt;`, `&amp;`), ce qui abîmait le texte, le titre et la recherche.
- `notes sync-entities` répare les notes enregistrées avant la correction.

## v0.15.0 : zoom du graphe, sélection multiple (7 nov. 2026)

- Graphe : zoom à la molette, au pincement ou par boutons, et « Recentrer ».
- Dossiers : sélection multiple (⌘-clic, ⇧-clic) pour déplacer ou supprimer plusieurs éléments.
- Corbeille : suppression définitive d'un seul élément (`DELETE /api/trash/{id}`).
- Les tests de bout en bout ne laissent plus rien derrière eux ; nouveaux parcours glisser-déposer et corbeille.

## v0.14.0 : favoris, menu des tags, barre réduite (7 nov. 2026)

- Un dossier se met en favori par clic droit et apparaît sous « Favoris » dans la barre latérale.
- Clic droit sur un tag de la barre latérale : renommer, supprimer (avec confirmation).
- Repliée, la barre latérale reste à l'écran sous forme de barre d'icônes.
- Réglages : l'import se fait dans le dossier choisi (`POST /api/import?parent=`).

## v0.13.0 : page Réglages, export et import depuis l'app (7 nov. 2026)

- Nouvelle page Réglages, avec Exporter (zip de `.md`) et Importer (zip).
- API : `GET /api/export` et `POST /api/import`.

## v0.12.0 : export et import en markdown (7 nov. 2026)

- `notes export <répertoire> [dossier]` écrit les notes en fichiers `<titre>.md`, un répertoire par dossier. Les liens redeviennent `[[Titre]]`.
- `notes import <répertoire> [--parent dossier]` ajoute un répertoire de `.md` (un export, un vault Obsidian…), tout ou rien. Un texte sans titre prend le nom de son fichier.

## v0.11.0 : barre latérale adaptable, noms de dossier uniques (7 nov. 2026)

- Barre latérale redimensionnable, repliable (⌘\\) et en tiroir sur mobile.
- Deux dossiers d'un même dossier ne peuvent plus porter le même nom : l'API répond 409, l'app l'explique. Les doublons existants sont renommés `Nom (2)` au démarrage.

## v0.10.0 : clavier et accès rapide (7 nov. 2026)

- Palette ⌘K : récentes, recherche, actions, thème. Raccourcis `/`, `N`, `⇧N`.
- Notes épinglées (menu, page de la note, `notes edit note --pin`) et récentes dans la barre latérale.
- Bouton thème clair / sombre, interface en français.
- Tests de bout en bout dans Chrome (Playwright) : `make e2e`.

## v0.9.1 (7 nov. 2026)

- Correction : un clic sur un `[[lien]]` ouvre bien la note.

## v0.9.0 : liens entre notes (7 nov. 2026)

- `[[Titre]]` (ou `[[/Dossier/Titre]]`) relie deux notes. Dès qu'il désigne une seule note, le lien devient `[Titre](note:<id>)` et suit cette note par son id.
- Liens et rétroliens sous chaque note, liens dans le graphe.
- Dans l'éditeur, taper `[[` propose les notes, un clic sur un lien l'ouvre.
- Nouvelle commande `notes sync-links` pour une base existante.

## v0.8.1 : style plus léger (7 nov. 2026)

- Gris chauds façon Notion, mode sombre plus profond et mieux contrasté.
- Listes sans traits entre les lignes, icônes de dossier grises, tags en petites étiquettes plates.
- Marges et arrondis réduits, titres de page en semi-gras.

## v0.8.0 : titres tirés du contenu (6 nov. 2026)

- Le titre d'une note est son premier titre markdown, sinon ses premiers mots. Voir [Titres et tags](Titres-et-tags).
- L'éditeur n'a plus de champ titre.
- **Incompatible** : l'API refuse `title` pour une note, la CLI n'a plus `--title` ni `--no-title` pour les notes.
- Nouvelle commande `notes sync-titles` pour mettre à niveau une base existante.

## v0.7.0 : nouveau design (6 nov. 2026)

- Design repris de la version précédente : panneaux flottants, gris neutres, bleu, polices Reddit Sans et Geist Mono servies par l'app.
- Vue **mosaïque** en plus de la liste, dans les dossiers, la recherche et les tags.
- Tags en pastilles en bas de la barre latérale, nombre de notes sur la page du tag.
- Écrans vides expliqués, avec une action proposée.
- Graphe : déplacement au glisser, sans barre de défilement.
- Couleurs réglables par clé (voir [Thème](Thème)), pages en pleine largeur.
- Renommer et supprimer un dossier passent par le clic droit.

## v0.6.0 : graphe des notes (5 nov. 2026)

- Les notes reliées par leurs tags communs, dans l'app et par l'API.

## v0.5.0 : web app (5 nov. 2026)

- Dossiers avec glisser-déposer, éditeur avec enregistrement automatique, notes liées, pages tag, recherche et corbeille.
- `make up` / `make down` lancent et arrêtent toute la stack depuis la racine.

## v0.4.0 : tags tirés du texte (5 nov. 2026)

- Les `#mots` du texte sont les tags de la note ; renommer ou supprimer un tag corrige le texte.
- Commande `notes sync-tags`.

## v0.3.0 : contrat OpenAPI (4 nov. 2026)

- Contrat OpenAPI généré depuis les routes, route pour vider la corbeille.

## v0.2.0 : API (2 nov. 2026)

- `notes serve` : API HTTP limitée à la machine et à l'origine de l'app, lancée dans Docker.
- CLI complète : notes, dossiers, tags, déplacement, finder, graphe, recherche, récents, corbeille, chemins à la place des UUID, sortie `--json`.

## v0.0.1 et v0.0.0 (oct. 2026)

- Nouvelle architecture du projet, base de données et tables.
