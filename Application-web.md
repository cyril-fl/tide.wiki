# Application web

L'app demande de se connecter avec un compte. Un admin le crée (`notes user add <nom>`, ou depuis Réglages > Utilisateurs), ou **Créer un compte** sur la page de connexion : sur invitation d'un admin (un lien à usage unique, valable 7 jours, reçu de lui) ou librement si le serveur l'autorise, en choisissant son propre nom et son mot de passe. La session dure 30 jours, prolongés à chaque usage. Après plusieurs mauvais mots de passe d'affilée, la connexion fait attendre de plus en plus longtemps (30 s, puis 1 min, 5 min, 15 min, jusqu'à 1 h).

![Page de connexion](images/app-connexion.png)

## Compte

L'avatar en bas de la barre latérale (réduite ou non) ouvre un menu : **Compte**, **Réglages**, **Se déconnecter**. La page Compte change :

- l'**avatar** : une image PNG, JPEG, GIF ou WebP, recadrée en carré ; sans elle, les initiales ;
- le **nom** qui sert à se connecter ;
- le **mot de passe**, en donnant l'actuel. Les autres appareils sont déconnectés, celui-ci reste connecté ;
- les **jetons d'API**, pour un script ou un agent : on nomme le jeton, on choisit sa durée (7, 30, 90 jours, 1 an ou sans limite), et il s'affiche une seule fois, avec un bouton pour le copier. Chaque jeton montre sa création, son dernier usage et son expiration, et se révoque après confirmation. Un jeton agit sur les notes, dossiers, tags et fichiers, mais ne gère pas le compte (ni jetons, ni mot de passe, ni réglages).

![La page Compte, avec un avatar](images/app-compte.png)

![Les notes à la racine, un dossier en favori](images/app-notes.png)

## Palette et raccourcis

- **⌘K** (ou `/`, ou le bouton **Rechercher**) ouvre la palette : notes récentes, recherche dans les titres et le texte (les notes dont le titre contient le texte d'abord, puis celles dont un titre de section le contient, puis les plus citées par des rétroliens, les plus récemment modifiées, et le chemin), actions (nouvelle note, nouveau dossier, importer, graphe, corbeille, et en formule Ultra **Remplacer dans toutes les notes**) et choix du mode clair ou sombre.

![Palette de commandes](images/app-palette.png)
- **N** crée une note dans le dossier affiché, **T** une note qui commence par un snippet, **⇧N** un dossier, **⌘\\** replie la barre latérale. Ces touches ne réagissent pas pendant la saisie, ni dans un menu ouvert (menu `/`, clic droit).

## Barre latérale

Elle se redimensionne en tirant son bord (sa largeur est gardée d'une visite à l'autre), se replie avec le bouton en bas à droite ou ⌘\\, et devient un tiroir sur petit écran. Repliée, elle reste visible sous forme de barre d'icônes : recherche, notes, graphe, corbeille, réglages, thème, et le bouton pour la déployer.

Ses listes, dans leur ordre par défaut (chaque compte peut le changer, voir **Navigation** plus bas) :

- **Graphe**, sous la recherche : les notes reliées par leurs liens et leurs tags communs.
- **Épinglées** et **Récentes** (les 5 dernières modifiées, hors notes déjà épinglées). Une note verrouillée y porte aussi son cadenas ; la palette **Rechercher** le montre de la même façon.
- **Notes** : la racine. Les dossiers s'affichent en arbre en dessous.
- **Favoris** : les dossiers mis en favori, en haut.
- **Dossiers intelligents** (mode avancé) : sous les dossiers, chacun avec son icône ; ils se réordonnent par glisser-déposer. Un dossier intelligent est une recherche rejouée à chaque ouverture : des tags (n'importe lequel ou tous), des dossiers inclus ou exclus, des dates de création et de modification, un texte. Il se crée depuis **Dossier intelligent** dans le menu de création de la racine, se modifie ou se supprime dans Réglages > Dossiers intelligents.
- Réglages > Apparence > **Navigation** choisit d'afficher ou non les listes **Favoris**, **Épinglées**, **Récentes**, **Dossiers**, **Dossiers intelligents** et **Tags** ; en formule Avancé, elles se réordonnent par glisser-déposer (poignée à gauche de chaque ligne), et masquer les dossiers demande la formule Ultra. Ce choix suit le compte d'un appareil à l'autre.
- **Tags** : en bas, sous forme de pastilles. Un clic ouvre la page du tag ; un clic droit propose de le renommer ou de le supprimer (après confirmation, car le tag est aussi effacé du texte de ses notes).
- **Corbeille**, **Réglages**, **Mode clair / sombre** et **Nouveau dossier**, tout en bas. En mode système, pas de bouton clair / sombre : c'est le système qui décide.

L'onglet du navigateur affiche « Notes - » suivi du titre de la note, du dossier ou du tag ouvert.

## Dossiers

- Le bouton en haut à droite bascule entre **liste** et **mosaïque**. Le choix vaut pour toutes les vues et se range sur le compte : il suit d'un appareil à l'autre.
- **Glisser-déposer** un élément sur un dossier (dans la vue ou dans la barre latérale) l'y déplace.
- **Sélection multiple** : ⌘-clic (Ctrl hors macOS) ajoute ou retire un élément, ⇧-clic sélectionne une plage. Une barre propose alors **Déplacer vers…** et **Supprimer** ; glisser un élément sélectionné emmène toute la sélection. Échap annule.
- **Clic droit** sur un dossier : nouvelle note, nouveau dossier, ajouter aux favoris, renommer, supprimer, **Exporter** (ce dossier seul, en zip, avec ses sous-dossiers et ses images). Renommer et supprimer un dossier ne se font que par ce menu. Sur une note : épingler, supprimer, partager, exporter. Une sélection s'exporte de la même façon.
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
- Si la note a changé sur un autre appareil pendant que l'éditeur est ouvert, les deux textes fusionnent ligne à ligne à l'enregistrement suivant, sans rien perdre, avec un message prévenant de la fusion. Les lignes changées au même endroit des deux côtés ouvrent une fenêtre **Conflits** : pour chacune, choisir **Ici**, **Autre appareil** ou **Les deux** (ou **Garder l'autre partout** pour le reste), puis **Enregistrer** ; ton texte reste de toute façon dans l'historique. Si la fusion n'est pas possible, l'app prévient que rien n'est plus enregistré, et **Recharger** garde ton texte dans l'historique avant de relire la note telle qu'enregistrée ailleurs.
- Quand le texte change, l'ancien est gardé comme version de la note : une par séance d'écriture (une pause de 15 minutes la clôt), au moins une par heure, sans limite de nombre. L'historique se consulte en mode avancé.
- Le bouton **Mode source**, en bas de la note, montre son markdown en texte brut dans un éditeur CodeMirror : multi-curseur (Ctrl+G ajoute le curseur sur l'occurrence suivante, Ctrl+Shift+G le retire, Ctrl+D sous Safari) et sa propre recherche-remplacement (Ctrl+F). Ce qu'on y tape s'enregistre comme dans l'éditeur ; rappuyer sur le bouton revient à l'éditeur, qui repart de ce texte. Le plan du panneau et le compteur de mots n'y sont pas affichés.
- Sur un écran tactile, la barre d'outils gagne **Annuler**, **Rétablir**, **Tout sélectionner**, **Vider la note** (une fois confirmé), un bouton bloc de code et un bouton pour importer une image ou un fichier (depuis l'appareil photo sur un téléphone) ; elle défile sur elle-même sans faire défiler la note. Un appui long ouvre le menu natif de copier-coller du téléphone plutôt que le menu du clic droit de l'app.
- `![[Note]]` inclut cette note en lecture seule sous le lien qui la désigne, `![[Note#Titre]]` n'en inclut qu'une section ; tableaux, encadrés et diagrammes de la note incluse se dessinent. Taper `![[` propose les notes à inclure.
- Un PDF, un zip, un son ou une vidéo cité dans une note en devient une **pièce jointe**, en lien qui le télécharge.
- Un bloc de code `` ```mermaid `` se dessine en diagramme (code visible tant que le curseur y est), et les formules LaTeX `$en ligne$` ou `$$en bloc$$` se dessinent avec KaTeX ; un clic sur une formule ou un diagramme rouvre son code à modifier. Un menu au-dessus d'un bloc de code choisit son langage, Mermaid compris, et transforme un bloc LaTeX en formule.

![Un diagramme Mermaid et une formule LaTeX dessinés dans une note](images/app-diagramme-formule.png)
- Une note vidée de son texte part à la corbeille.
- L'épingle en haut de la note l'épingle ou la désépingle, sans changer sa date de modification.
- Le **cadenas** en bas de la note la verrouille en lecture seule (« Verrouiller en lecture seule ») : le texte ne se modifie plus, ni dans l'éditeur ni en mode source, sa barre d'outils disparaît, et « Renommer » de la palette est refusé. Un nouveau clic la déverrouille. Pour éviter qu'un appui maladroit sur le téléphone modifie une note de référence. La note verrouillée porte un petit cadenas dans son dossier (carte ou liste), dans **Épinglées**, dans **Récentes** et dans la palette de recherche.

![Un dossier en grille : la note verrouillée porte un cadenas sur sa carte](images/app-note-verrouillee.png)
- **⌘F** cherche dans le texte de la note ouverte (éditeur riche) : chaque occurrence est surlignée, un compteur (« 3/12 ») la situe, et on remplace une occurrence ou toutes. Le mode source a la recherche de son propre éditeur.
- Sous la note : ses **Liens**, ses **Rétroliens** (les notes qui la citent) et les notes aux **Mêmes tags** (Réglages > Apparence > **Notes aux mêmes tags** : 20, 50 par défaut, 100 ou toutes ; les autres sont comptées, avec des liens vers leurs tags). En mode avancé, sur grand écran, elles passent dans le panneau de contexte.

![Une note ouverte, avec un lien et ses tags](images/app-note.png)

![Une image dans une note, et les snippets proposés après ;;](images/app-note-image.png)

![Une note en mode source : son markdown en texte brut](images/app-pro-source.png)

## Tags

La page d'un tag affiche le nombre de notes et la liste (ou la mosaïque) de ces notes. On peut y renommer le tag ou le supprimer : le texte de toutes ses notes est corrigé.

## Graphe

- Chaque note est un point, et chaque tag aussi, d'autant plus gros qu'il porte de notes. Un trait relie une note à ses tags, un trait plus épais deux notes liées par un `[[lien]]`. Un tag rare tire ses notes plus fort qu'un tag que tout le monde porte.
- Survoler une note (ou un tag) la fait passer devant avec ses voisines et les traits qui les relient.
- Les titres apparaissent selon le zoom : tous sur un petit graphe, sinon les plus gros tags d'abord, puis les notes en zoomant.
- Le serveur calcule la disposition et la garde : tous les appareils voient le même graphe, et une note modifiée ne déplace que ce qui a changé. La première fois, un gros compte attend quelques secondes (« Placement des notes… »).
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

- **Général** : en Standard, le compte connecté, avec un lien vers la page Compte (en Avancé, le menu des réglages a le sien) ; la langue (français ou anglais), la formule (voir [Mode avancé](#mode-avancé)), et pour un admin la version du serveur.
- **Apparence** : le thème, choisi d'un clic sur sa miniature (Notes, Dracula, Catppuccin, Nord, Gruvbox, Everforest), et le mode (système, clair, sombre). Voir [Thème](Thème).
- **Éditeur** : les **snippets**, du markdown nommé, ajouté, modifié ou supprimé ici. Son contenu peut partir du texte d'une note existante (**Depuis une note…** dans la fenêtre du snippet, sans le titre de la note, qui devient le nom s'il est vide). Il s'insère dans une note avec `;;`, ou donne le texte de départ d'une nouvelle note (**T**, ou « Nouvelle note depuis un snippet » dans la palette) ; cette note n'est créée qu'une fois qu'on y tape. Un `#tag` du snippet devient un tag de la note.
- **Données** :
  - **Exporter** télécharge toutes les notes en zip : un répertoire par dossier, un fichier `<titre>.md` par note, les images dans `_files/`. Les liens redeviennent `[[Titre]]`. Un dossier ou une sélection s'exporte seul de la même façon, depuis son clic droit.
  - **Importer** ouvre une fenêtre : **Importer dans** choisit le dossier de destination (la racine par défaut), puis on dépose ou choisit un zip (un export, un vault Obsidian…), des fichiers `.md` et leurs images, ou un dossier entier, déposé dans la zone ou choisi avec **Choisir un dossier** (ses sous-dossiers deviennent des dossiers ; seuls les `.md`, les images et les pièces jointes sont envoyés, pas les zips qu'il contient). Un zip s'importe seul, sans autres fichiers à côté ; ses fichiers cachés (`.obsidian`, le `__MACOSX` d'un zip du Finder) sont ignorés. Deux fichiers de même nom ajoutés un par un sont signalés et bloquent l'import : on en retire un, ou on importe leurs dossiers. C'est tout ou rien : si un dossier existe déjà à cet endroit, rien n'est importé.

    ![La fenêtre d'import : le dossier de destination, la zone où déposer les fichiers, le bouton Choisir un dossier et deux notes prêtes à importer](images/app-import.png)

    Un texte sans titre prend le nom de son fichier. Une image citée par un chemin relatif devient une image de la note, comme une image d'Obsidian écrite `![[image.png]]`, retrouvée par son nom où qu'elle soit dans le vault. Sa largeur `![[image.png|300]]` devient une taille : petite jusqu'à 300 px, moyenne jusqu'à 600 px, sa taille d'origine au-delà. Les fichiers qu'une note cite en lien ou en `![[inclusion]]` deviennent des pièces jointes.
  - **Stockage** : l'espace utilisé sur le serveur et le nombre de fichiers, par type (images, documents, sons, vidéos), avec le nombre de notes et leur taille, visible à tous ; la liste détaillée, par pages de 20, est réservée au mode avancé.
  - **Corbeille** : la durée avant l'effacement définitif (7, 30, 90, 365 jours, ou jamais).
  - **Zone de danger** : supprime pour de bon toutes les notes, dossiers, tags et images du compte, corbeille comprise, après confirmation. Le compte et ses réglages restent.
- **Dossiers intelligents** (mode avancé) : la liste des dossiers intelligents, chacun modifiable ou supprimable.
- **Liens** : les liens en attente et ambigus, un `[[Note#Titre]]` dont la note visée n'a pas ce titre, et les fichiers cités que le serveur n'a plus, pour toutes les notes du compte.
- La **formule** du compte, Standard, Avancé ou Ultra, se choisit dans Général, dans des onglets, avec un tableau qui les compare fonctionnalité par fonctionnalité, rangées en Affichage, Édition, Navigation et Données ; le badge « Actuel » marque la formule du compte.

![Le tableau comparatif des formules Standard et Avancé](images/app-formules.png)
- **Utilisateurs** (compte admin seulement) : les comptes du serveur (recherche, suppression après confirmation) et les invitations en cours, chacune avec son lien à copier et une date d'expiration ; **Inviter** en crée une nouvelle, valable 7 jours, à usage unique. Pour un mot de passe oublié, **Réinitialiser le mot de passe** crée un nouveau mot de passe, affiché une seule fois (à transmettre à la personne), et déconnecte tous ses appareils.

![Réglages > Utilisateurs : les comptes du serveur et une invitation en cours](images/app-utilisateurs.png)

![Les réglages, thème Dracula en mode sombre](images/app-reglages-dracula.png)

![Les snippets, la corbeille, les données et la zone de danger](images/app-reglages-snippets.png)

## Mode avancé

La formule **Avancé** du compte (Réglages > Général, Standard par défaut ; **Ultra** ajoute le remplacement dans toutes les notes et le masquage des dossiers de la barre latérale) ajoute des outils pour un usage avancé. Elle se range sur le compte : elle suit d'un appareil à l'autre. Les blocs de code colorés et les tableaux ou encadrés déjà écrits restent lisibles et modifiables en Standard ; seule leur insertion reste réservée à l'Avancé.

- **Panneau de contexte** : sur grand écran (1024 px et plus), un panneau à droite de la note affiche :
  - son **plan**, les titres de la note ; un clic sur l'un d'eux y mène ;
  - ses **notes liées** : liens, rétroliens (avec la ligne qui porte le lien) et mêmes tags, qui quittent alors le pied de la note ;
  - son **historique** : les versions de la note, repliable comme les notes liées. La plus récente est le texte actuel, datée de son dernier enregistrement : une note jamais modifiée, une note importée par exemple, en a donc déjà une. Les suivantes sont les anciens textes, une par séance d'écriture (une pause de 15 minutes la clôt) et au moins une par heure, sans limite de nombre. Un clic sur une version l'affiche ; **Comparer**, **Nouvelle note depuis cette version** et **Restaurer cette version** sont des icônes avec une bulle d'aide. Restaurer remet le texte dans la note, comme une frappe (enregistré, annulable par **⌘Z**) ; une nouvelle note reprend le texte et les tags de la version. Sur le texte actuel, seule **Nouvelle note depuis cette version** est active. Une note créée ainsi se souvient de son original : **Fusionner dans la note d'origine** y rapporte ses changements, ligne à ligne depuis le texte dont la copie est partie. Si la copie et l'original ont changé au même endroit, la fenêtre **Conflits** laisse choisir pour chaque ligne **Garder la copie**, **Garder l'origine** ou **Les deux** (ou **Garder l'origine partout**) ; rien n'est enregistré si on annule, et l'ancien texte de l'original reste dans son historique. La fusion est refusée si l'original est supprimé ou verrouillé. Sur téléphone, sans panneau, l'historique est sous le texte ;
  - en bas, le **graphe** de la note et de ses voisines (les notes qui partagent avec elle un `[[lien]]` ou un tag). Chaque note y est une icône ; la survoler ouvre sa fiche, comme sur la page Graphe. La molette fait défiler le panneau, ⌘ (ou Ctrl) + molette zoome. Un lien ajouté ou retiré, ou une note renommée, s'y voit sans recharger.
- **Mode focus** : le bouton en bas à droite de la note, ou **⌘.**, ne laisse que la note à l'écran, sans barre latérale ni panneau. Il se coupe de la même façon, ou en changeant de page.
- **Menu `/`** : taper `/` au début d'un mot ouvre un menu sous le curseur pour changer la ligne en texte, citation, bloc de code, séparateur, tableau, formule ou diagramme, avec des sous-menus **Titres** (1 à 3), **Listes** (à puces, numérotée, tâches) et **Encadrés**. On s'y déplace à la souris, aux flèches ou en tapant la première lettre d'une entrée ; le choix efface le `/`, **Retour arrière** l'efface et ferme le menu, un deuxième `/` s'écrit (`//`), **Échap** le laisse dans le texte. Dans un bloc de code, `/` reste du texte.
- **Tableaux** : « Tableau » dans le menu `/` insère un tableau avec sa ligne d'en-tête ; **Tab** passe à la cellule suivante. Dans le tableau, une barre au-dessus ajoute une ligne ou une colonne, ou supprime la ligne, la colonne ou le tableau. Il s'enregistre en tableau Markdown.
- **Encadrés** : une citation qui commence par `[!type]` (`> [!note]`, la syntaxe d'Obsidian et GitHub) devient un encadré coloré, avec son type au-dessus, écrit dans la langue du compte (NOTE, ASTUCE, ATTENTION, DANGER) : note en bleu, astuce (`tip`) en vert, attention (`warning`) en orange, danger en rouge, les autres types en bleu. Un titre sur la même ligne (`> [!tip] Bagages`) est gardé. Le sous-menu « Encadrés » du menu `/` en insère un.
- **Diagrammes et formules** : un bloc de code `` ```mermaid `` se dessine en diagramme, le code restant visible tant que le curseur y est ; une formule LaTeX, `$en ligne$` ou `$$en bloc$$` (sur plusieurs lignes), se dessine avec KaTeX, chargé à la demande. Un clic rouvre le code à modifier ; pendant l'édition, le code est au-dessus du dessin dans un même encadré, une erreur s'y affichant en rouge. Un menu au-dessus d'un bloc de code choisit son langage, Mermaid compris, et transforme un bloc LaTeX en formule. Un diagramme se dessine aussi dans une note incluse par `![[Note]]`.
- **Clic droit** : dans une note, le clic droit ouvre le même menu que `/`, avec ses sous-menus, appliqué à la ligne cliquée.
- **`[[` trié par tags** : le menu proposé en tapant `[[` offre d'abord les notes qui partagent le plus de tags avec la note ouverte.
- **Palette étendue** : la palette **⌘K** ajoute **Déplacer vers…** pour la note ou le dossier affiché (le dossier d'arrivée se cherche par son chemin), **Renommer** pour la note, le dossier ou le tag affiché (le nouveau nom d'une note s'écrit dans son premier titre, ou dans un titre ajouté en haut si elle n'en a pas ; l'éditeur et le mode source le montrent aussitôt) et **Changer de thème**, le thème actuel coché.
- **Compteur de mots** : le pied de la note affiche son nombre de mots, mis à jour à la frappe ; la ponctuation et les emoji ne comptent pas.
- **Réglages** : la barre latérale devient le menu des réglages, avec une page par section.
- **Stockage** : la liste détaillée des fichiers du compte, par pages de 20 (la barre d'occupation par type reste visible à tous).

![Une note en mode avancé : le plan, les notes liées et le graphe dans le panneau de contexte ; des cartes de lien dans le texte](images/app-pro-panneau.png)

![Un tableau dans une note, et la barre pour ajouter ou supprimer lignes et colonnes](images/app-pro-tableau.png)

![Un bloc de code Go coloré dans une note](images/app-pro-code.png)

![Des encadrés note, astuce, attention et danger dans une note](images/app-pro-encadres.png)

![Le menu / ouvert sous la ligne, et son sous-menu Encadrés](images/app-pro-menu-slash.png)

![Le menu du clic droit dans une note, et son sous-menu Titres](images/app-pro-clic-droit.png)

![La palette ⌘K et ses thèmes, le thème actuel coché](images/app-pro-palette-theme.png)

![La même note en mode focus](images/app-pro-focus.png)

![Les réglages en mode avancé, une page par section](images/app-pro-reglages.png)

## Sur téléphone

Sur petit écran, la barre latérale devient un tiroir, ouvert par le bouton en haut à gauche.

![L'app sur un téléphone](images/app-telephone.png)
