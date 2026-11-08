# Application web

L'app demande de se connecter avec un compte créé sur le serveur (`notes user add <nom>`). La session dure 30 jours, prolongés à chaque usage. Après plusieurs mauvais mots de passe d'affilée, la connexion fait attendre de plus en plus longtemps (30 s, puis 1 min, 5 min, 15 min, jusqu'à 1 h).

![Page de connexion](images/app-connexion.png)

## Compte

L'avatar en bas de la barre latérale (réduite ou non) ouvre un menu : **Compte**, **Réglages**, **Se déconnecter**. La page Compte change :

- l'**avatar** : une image PNG, JPEG, GIF ou WebP, recadrée en carré ; sans elle, les initiales ;
- le **nom** qui sert à se connecter ;
- le **mot de passe**, en donnant l'actuel. Les autres appareils sont déconnectés, celui-ci reste connecté.

![La page Compte, avec un avatar](images/app-compte.png)

![Les notes à la racine, un dossier en favori](images/app-notes.png)

## Palette et raccourcis

- **⌘K** (ou `/`, ou le bouton **Rechercher**) ouvre la palette : notes récentes, recherche dans les titres et le texte, actions (nouvelle note, nouveau dossier, graphe, corbeille) et choix du mode clair ou sombre.

![Palette de commandes](images/app-palette.png)
- **N** crée une note dans le dossier affiché, **T** une note qui commence par un snippet, **⇧N** un dossier, **⌘\\** replie la barre latérale. Ces touches ne réagissent pas pendant la saisie, ni dans un menu ouvert (menu `/`, clic droit).

## Barre latérale

Elle se redimensionne en tirant son bord (sa largeur est gardée d'une visite à l'autre), se replie avec le bouton en bas à droite ou ⌘\\, et devient un tiroir sur petit écran. Repliée, elle reste visible sous forme de barre d'icônes : recherche, notes, graphe, corbeille, réglages, thème, et le bouton pour la déployer.

- **Graphe**, sous la recherche : les notes reliées par leurs liens et leurs tags communs.
- **Épinglées** et **Récentes** (les 5 dernières modifiées, hors notes déjà épinglées). Une note verrouillée y porte aussi son cadenas ; la palette **Rechercher** le montre de la même façon.
- **Notes** : la racine. Les dossiers s'affichent en arbre en dessous.
- **Favoris** : les dossiers mis en favori, en haut.
- **Tags** : en bas, sous forme de pastilles. Un clic ouvre la page du tag ; un clic droit propose de le renommer ou de le supprimer (après confirmation, car le tag est aussi effacé du texte de ses notes).
- **Corbeille**, **Réglages**, **Mode clair / sombre** et **Nouveau dossier**, tout en bas. En mode système, pas de bouton clair / sombre : c'est le système qui décide.

L'onglet du navigateur affiche « Notes - » suivi du titre de la note, du dossier ou du tag ouvert.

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
- Écrire `#idée` dans le texte crée le tag et le lie à la note. Taper `#` propose les tags existants.
- Taper `[[` propose les notes : choisir l'une d'elles insère un lien `[[Titre]]`. Un clic sur un lien ouvre la note. Voir [Titres et tags](Titres-et-tags).
- Un **lien web** ou une **adresse mail** s'affiche en hyperlien, en **mini** carte ou en **large** carte, comme dans Apple Notes. Un clic sur le lien propose les trois tailles et « Ouvrir le lien ». Un nouveau lien, collé ou ajouté, est une mini carte ; une adresse mail devient un lien `mailto:`. La carte montre le texte, le domaine et l'icône du site, sans appel réseau. Dans le markdown, la taille est le titre du lien : `[Texte](https://… "mini")`.
- **Coller ou glisser une image** (PNG, JPEG, GIF, WebP, 20 Mo au plus) l'insère à cet endroit. Elle suit la note dans la corbeille ; retirée du texte, elle reste le temps de la corbeille, au cas où on annule.
- Un clic sur une image propose sa taille : **Taille d'origine** (par défaut), **Petite**, **Moyenne** ou **Grande** (toute la largeur de la note). Le menu reste visible en faisant défiler la note, même le long d'une grande image. Dans le markdown, la taille est le titre de l'image : `![photo.png](/api/files/… "small")`, comme pour les cartes de liens.

  ![Une image sélectionnée et son menu de tailles : taille d'origine, petite, moyenne, grande](images/app-note-image-taille.png)
- Taper `;;` propose les **snippets** (voir Réglages) : celui choisi s'insère au curseur, et ses `#tags` s'ajoutent à la note.
- L'enregistrement est automatique, environ une seconde et demie après la dernière frappe, et aussi en quittant la page.
- Si la note a été modifiée sur un autre appareil depuis son ouverture, elle n'est pas écrasée : l'app prévient (« La note a changé sur un autre appareil… ») et n'enregistre plus rien. **Recharger**, dans ce message, copie ton texte dans le presse-papier puis relit la note telle qu'enregistrée ailleurs : il reste à y recoller ce qui manque.
- Quand le texte change, l'ancien est gardé comme version de la note, au plus une fois toutes les 5 minutes (les 50 dernières). L'historique se consulte en mode Pro.
- Le bouton **Mode source**, en bas de la note, montre son markdown en texte brut. Ce qu'on y tape s'enregistre comme dans l'éditeur ; rappuyer sur le bouton revient à l'éditeur, qui repart de ce texte. Le plan du panneau et le compteur de mots n'y sont pas affichés.
- Une note vidée de son texte part à la corbeille.
- L'épingle en haut de la note l'épingle ou la désépingle, sans changer sa date de modification.
- Le **cadenas** en bas de la note la verrouille en lecture seule (« Verrouiller en lecture seule ») : le texte ne se modifie plus, ni dans l'éditeur ni en mode source, sa barre d'outils disparaît, et « Renommer » de la palette est refusé. Un nouveau clic la déverrouille. Pour éviter qu'un appui maladroit sur le téléphone modifie une note de référence. La note verrouillée porte un petit cadenas dans son dossier (carte ou liste), dans **Épinglées**, dans **Récentes** et dans la palette de recherche.

![Un dossier en grille : la note verrouillée porte un cadenas sur sa carte](images/app-note-verrouillee.png)
- Sous la note : ses **Liens**, ses **Rétroliens** (les notes qui la citent) et les notes aux **Mêmes tags**. En mode Pro, sur grand écran, elles passent dans le panneau de contexte.

![Une note ouverte, avec un lien et ses tags](images/app-note.png)

![Une image dans une note, et les snippets proposés après ;;](images/app-note-image.png)

![Une note en mode source : son markdown en texte brut](images/app-pro-source.png)

## Tags

La page d'un tag affiche le nombre de notes et la liste (ou la mosaïque) de ces notes. On peut y renommer le tag ou le supprimer : le texte de toutes ses notes est corrigé.

## Graphe

- Chaque note est un point. Un trait plein relie deux notes liées par un `[[lien]]`, un pointillé deux notes qui partagent seulement des tags. Plus elles en partagent, plus le trait est épais.
- Survoler une note met en avant ses liens et affiche les tags qui les créent.
- **Glisser** le fond pour se déplacer. Un clic sur une note l'ouvre.
- **Zoomer** à la molette, en pinçant le trackpad ou avec les boutons + et − en bas à droite : les notes s'écartent, les titres gardent leur taille. **Recentrer** remet la vue de départ.
- Depuis les notes liées sous la note ou le mini-graphe du panneau de contexte, **Voir le graphe** ouvre le graphe complet en mettant la note en avant. Le chemin en bas du graphe permet de revenir à son dossier.

![Le graphe en mode sombre](images/app-graphe.png)

![Le graphe ouvert depuis une note, avec le chemin de retour vers son dossier](images/app-graphe-retour.png)

## Corbeille

Les notes et dossiers supprimés y restent le temps choisi dans Réglages > Données (30 jours par défaut), puis sont effacés. **Restaurer** remet un élément à sa place, la croix le supprime définitivement (avec ce qui est parti avec lui, après confirmation), **Vider** efface tout immédiatement.

## Réglages

Le menu de l'avatar en bas de la barre latérale (ou « Réglages » dans la palette) ouvre la page des réglages. Ils sont rangés sur le compte (`PATCH /api/me`) : ils suivent d'un appareil à l'autre.

Ils se répartissent en sections :

- **Général** : le compte connecté, avec un lien vers la page Compte, et la langue (français ou anglais).
- **Apparence** : le thème, choisi d'un clic sur sa miniature (Notes, Dracula, Catppuccin, Nord, Gruvbox, Everforest), et le mode (système, clair, sombre). Voir [Thème](Thème).
- **Éditeur** : les **snippets**, du markdown nommé, ajouté, modifié ou supprimé ici. Il s'insère dans une note avec `;;`, ou donne le texte de départ d'une nouvelle note (**T**, ou « Nouvelle note depuis un snippet » dans la palette) ; cette note n'est créée qu'une fois qu'on y tape. Un `#tag` du snippet devient un tag de la note.
- **Données** :
  - **Exporter** télécharge toutes les notes en zip : un répertoire par dossier, un fichier `<titre>.md` par note, les images dans `_files/`. Les liens redeviennent `[[Titre]]`.
  - **Importer** ouvre une fenêtre : **Importer dans** choisit le dossier de destination (la racine par défaut), puis on dépose ou choisit un zip (un export, un vault Obsidian…), des fichiers `.md` et leurs images, ou un dossier entier, déposé dans la zone ou choisi avec **Choisir un dossier** (ses sous-dossiers deviennent des dossiers ; seuls les `.md` et les images sont envoyés, pas les zips qu'il contient). Un zip s'importe seul, sans autres fichiers à côté ; ses fichiers cachés (`.obsidian`, le `__MACOSX` d'un zip du Finder) sont ignorés. Deux fichiers de même nom ajoutés un par un sont signalés et bloquent l'import : on en retire un, ou on importe leurs dossiers. C'est tout ou rien : si un dossier existe déjà à cet endroit, rien n'est importé.

    ![La fenêtre d'import : le dossier de destination, la zone où déposer les fichiers, le bouton Choisir un dossier et deux notes prêtes à importer](images/app-import.png)

    Un texte sans titre prend le nom de son fichier. Une image citée par un chemin relatif devient une image de la note, comme une image d'Obsidian écrite `![[image.png]]`, retrouvée par son nom où qu'elle soit dans le vault. Sa largeur `![[image.png|300]]` devient une taille : petite jusqu'à 300 px, moyenne jusqu'à 600 px, sa taille d'origine au-delà.
  - **Corbeille** : la durée avant l'effacement définitif (7, 30, 90, 365 jours, ou jamais).
  - **Zone de danger** : supprime pour de bon toutes les notes, dossiers, tags et images du compte, corbeille comprise, après confirmation. Le compte et ses réglages restent.
- **Mode Pro** : l'interrupteur du [mode Pro](#mode-pro), et un tableau qui compare Standard et Pro fonctionnalité par fonctionnalité, rangées en Affichage, Édition et Navigation ; le badge « Actuel » marque le mode du compte.

![Les réglages, thème Dracula en mode sombre](images/app-reglages-dracula.png)

![Les snippets, la corbeille, les données et la zone de danger](images/app-reglages-snippets.png)

## Mode Pro

Le mode Pro ajoute des outils pour un usage avancé. Il s'active dans Réglages > Mode Pro et se range sur le compte : il suit d'un appareil à l'autre.

- **Panneau de contexte** : sur grand écran (1024 px et plus), un panneau à droite de la note affiche :
  - son **plan**, les titres de la note ; un clic sur l'un d'eux y mène ;
  - ses **notes liées** : liens, rétroliens et mêmes tags, qui quittent alors le pied de la note ;
  - son **historique** : les anciennes versions de la note, repliable comme les notes liées. Un clic sur une version l'affiche, **Restaurer cette version** remet son texte dans la note, comme une frappe (enregistré, annulable par **⌘Z**). Sur téléphone, sans panneau, l'historique est sous le texte ;
  - en bas, le **graphe** de la note et de ses voisines (les notes qui partagent avec elle un `[[lien]]` ou un tag). Chaque note y est une icône ; la survoler ouvre sa fiche, comme sur la page Graphe. La molette fait défiler le panneau, ⌘ (ou Ctrl) + molette zoome. Un lien ajouté ou retiré, ou une note renommée, s'y voit sans recharger.
- **Mode focus** : le bouton en bas à droite de la note, ou **⌘.**, ne laisse que la note à l'écran, sans barre latérale ni panneau. Il se coupe de la même façon, ou en changeant de page.
- **Menu `/`** : taper `/` au début d'un mot ouvre un menu sous le curseur pour changer la ligne en texte, citation, bloc de code, séparateur ou tableau, avec des sous-menus **Titres** (1 à 3), **Listes** (à puces, numérotée, tâches) et **Encadrés**. On s'y déplace à la souris, aux flèches ou en tapant la première lettre d'une entrée ; le choix efface le `/`, **Retour arrière** l'efface et ferme le menu, un deuxième `/` s'écrit (`//`), **Échap** le laisse dans le texte. Dans un bloc de code, `/` reste du texte.
- **Tableaux** : « Tableau » dans le menu `/` insère un tableau avec sa ligne d'en-tête ; **Tab** passe à la cellule suivante. Dans le tableau, une barre au-dessus ajoute une ligne ou une colonne, ou supprime la ligne, la colonne ou le tableau. Il s'enregistre en tableau Markdown. Sans le mode Pro, un tableau déjà écrit (avec la CLI, un import ou le mode Pro) s'affiche et se modifie cellule par cellule, et reste un tableau à l'enregistrement.
- **Blocs de code colorés** : un bloc de code est coloré selon le langage écrit après ses trois accents graves (` ```go `), ou deviné s'il n'y en a pas, avec les couleurs du thème.
- **Encadrés** : une citation qui commence par `[!type]` (`> [!note]`, la syntaxe d'Obsidian et GitHub) devient un encadré coloré, avec son type au-dessus, écrit dans la langue du compte (NOTE, ASTUCE, ATTENTION, DANGER) : note en bleu, astuce (`tip`) en vert, attention (`warning`) en orange, danger en rouge, les autres types en bleu. Un titre sur la même ligne (`> [!tip] Bagages`) est gardé. Le sous-menu « Encadrés » du menu `/` en insère un. Sans le mode Pro, les encadrés déjà écrits s'affichent de même et gardent leur `[!type]` à l'enregistrement.
- **Clic droit** : dans une note, le clic droit (ou l'appui long) ouvre le même menu que `/`, avec ses sous-menus, appliqué à la ligne cliquée.
- **Palette étendue** : la palette **⌘K** ajoute **Déplacer vers…** pour la note ou le dossier affiché (le dossier d'arrivée se cherche par son chemin), **Renommer** pour la note, le dossier ou le tag affiché (le nouveau nom d'une note s'écrit dans son premier titre, ou dans un titre ajouté en haut si elle n'en a pas ; l'éditeur et le mode source le montrent aussitôt) et **Changer de thème**, le thème actuel coché.
- **Compteur de mots** : le pied de la note affiche son nombre de mots, mis à jour à la frappe ; la ponctuation et les emoji ne comptent pas.
- **Réglages** : la barre latérale devient le menu des réglages, avec une page par section.

![Une note en mode Pro : le plan, les notes liées et le graphe dans le panneau de contexte ; des cartes de lien dans le texte](images/app-pro-panneau.png)

![Un tableau dans une note, et la barre pour ajouter ou supprimer lignes et colonnes](images/app-pro-tableau.png)

![Un bloc de code Go coloré dans une note](images/app-pro-code.png)

![Des encadrés note, astuce, attention et danger dans une note](images/app-pro-encadres.png)

![Le menu / ouvert sous la ligne, et son sous-menu Encadrés](images/app-pro-menu-slash.png)

![Le menu du clic droit dans une note, et son sous-menu Titres](images/app-pro-clic-droit.png)

![La palette ⌘K et ses thèmes, le thème actuel coché](images/app-pro-palette-theme.png)

![La même note en mode focus](images/app-pro-focus.png)

![Les réglages en mode Pro, une page par section](images/app-pro-reglages.png)

## Sur téléphone

Sur petit écran, la barre latérale devient un tiroir, ouvert par le bouton en haut à gauche.

![L'app sur un téléphone](images/app-telephone.png)
