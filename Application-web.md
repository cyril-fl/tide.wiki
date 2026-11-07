# Application web

L'app demande de se connecter avec un compte créé sur le serveur (`notes user add <nom>`). La session dure 30 jours, prolongés à chaque usage. Réglages > Compte affiche le compte et permet de se déconnecter.

![Page de connexion](images/app-connexion.png)

![Les notes à la racine, un dossier en favori](images/app-notes.png)

## Palette et raccourcis

- **⌘K** (ou `/`, ou le bouton **Rechercher**) ouvre la palette : notes récentes, recherche dans les titres et le texte, actions (nouvelle note, nouveau dossier, graphe, corbeille) et choix du mode clair ou sombre.

![Palette de commandes](images/app-palette.png)
- **N** crée une note dans le dossier affiché, **⇧N** un dossier, **⌘\\** replie la barre latérale. Ces touches ne réagissent pas pendant la saisie.

## Barre latérale

Elle se redimensionne en tirant son bord (sa largeur est gardée d'une visite à l'autre), se replie avec le bouton en bas à droite ou ⌘\\, et devient un tiroir sur petit écran. Repliée, elle reste visible sous forme de barre d'icônes : recherche, notes, graphe, corbeille, réglages, thème, et le bouton pour la déployer.

- **Épinglées** et **Récentes** (les 5 dernières modifiées), en haut.
- **Notes** : la racine. Les dossiers s'affichent en arbre en dessous.
- **Graphe** : les notes reliées par leurs liens et leurs tags communs.
- **Favoris** : les dossiers mis en favori, en haut.
- **Tags** : en bas, sous forme de pastilles. Un clic ouvre la page du tag ; un clic droit propose de le renommer ou de le supprimer (après confirmation, car le tag est aussi effacé du texte de ses notes).
- **Corbeille**, **Réglages**, **Mode clair / sombre** et **Nouveau dossier**, tout en bas.

## Dossiers

- Le bouton en haut à droite bascule entre **liste** et **mosaïque**. Le choix vaut pour toutes les vues et se range sur le compte : il suit d'un appareil à l'autre.
- **Glisser-déposer** un élément sur un dossier (dans la vue ou dans la barre latérale) l'y déplace.
- **Sélection multiple** : ⌘-clic (Ctrl hors macOS) ajoute ou retire un élément, ⇧-clic sélectionne une plage. Une barre propose alors **Déplacer vers…** et **Supprimer** ; glisser un élément sélectionné emmène toute la sélection. Échap annule.
- **Clic droit** sur un dossier : nouvelle note, nouveau dossier, ajouter aux favoris, renommer, supprimer. Renommer et supprimer un dossier ne se font que par ce menu. Sur une note : épingler, supprimer.
- Un dossier vide propose directement de créer une note ou un dossier.
- Deux dossiers d'un même dossier ne peuvent pas porter le même nom, majuscules ou non (`Projets` et `projets` se heurtent) ; les notes, si.

## Éditeur

- Le texte est en markdown, avec une barre d'outils (titres, listes, cases à cocher, liens…).
- **Pas de champ titre** : le titre vient du contenu, voir [Titres et tags](Titres-et-tags). Commencer la note par un titre (`# Courses`) suffit.
- Écrire `#idée` dans le texte crée le tag et le lie à la note.
- Taper `[[` propose les notes : choisir l'une d'elles insère un lien `[[Titre]]`. Un clic sur un lien ouvre la note. Voir [Titres et tags](Titres-et-tags).
- L'enregistrement est automatique, environ une seconde et demie après la dernière frappe, et aussi en quittant la page.
- Une note vidée de son texte part à la corbeille.
- L'épingle en haut de la note l'épingle ou la désépingle, sans changer sa date de modification.
- Sous la note : ses **Liens**, ses **Rétroliens** (les notes qui la citent) et les notes aux **Mêmes tags**.

![Une note ouverte, avec un lien et ses tags](images/app-note.png)

## Tags

La page d'un tag affiche le nombre de notes et la liste (ou la mosaïque) de ces notes. On peut y renommer le tag ou le supprimer : le texte de toutes ses notes est corrigé.

## Graphe

- Chaque note est un point. Un trait plein relie deux notes liées par un `[[lien]]`, un pointillé deux notes qui partagent seulement des tags. Plus elles en partagent, plus le trait est épais.
- Survoler une note met en avant ses liens et affiche les tags qui les créent.
- **Glisser** le fond pour se déplacer. Un clic sur une note l'ouvre.
- **Zoomer** à la molette, en pinçant le trackpad ou avec les boutons + et − en bas à droite : les notes s'écartent, les titres gardent leur taille. **Recentrer** remet la vue de départ.

![Le graphe en mode sombre](images/app-graphe.png)

## Corbeille

Les notes et dossiers supprimés y restent le temps choisi dans Réglages > Corbeille (30 jours par défaut), puis sont effacés. **Restaurer** remet un élément à sa place, la croix le supprime définitivement (avec ce qui est parti avec lui, après confirmation), **Vider** efface tout immédiatement.

## Réglages

La roue dentée en bas de la barre latérale (ou « Réglages » dans la palette) ouvre la page des réglages. Ils sont rangés sur le compte (`PATCH /api/me`) : ils suivent d'un appareil à l'autre.

- **Compte** : le compte connecté, et la déconnexion.
- **Langue** : français ou anglais.
- **Apparence** : le thème, choisi d'un clic sur sa miniature (Notes, Dracula, Catppuccin, Nord, Gruvbox, Everforest), et le mode (système, clair, sombre). Voir [Thème](Thème).
- **Corbeille** : la durée avant l'effacement définitif (7, 30, 90, 365 jours, ou jamais).
- **Exporter** télécharge toutes les notes en zip : un répertoire par dossier, un fichier `<titre>.md` par note. Les liens redeviennent `[[Titre]]`.
- **Importer** ajoute les `.md` d'un zip (un export, un vault Obsidian…) au dossier choisi dans la liste à côté (la racine par défaut), tout ou rien : si un dossier du zip existe déjà à cet endroit, rien n'est importé. Un texte sans titre prend le nom de son fichier.

![Les réglages, thème Dracula en mode sombre](images/app-reglages-dracula.png)

## Sur téléphone

Sur petit écran, la barre latérale devient un tiroir, ouvert par le bouton en haut à gauche.

![L'app sur un téléphone](images/app-telephone.png)
