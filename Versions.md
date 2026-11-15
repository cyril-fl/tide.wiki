# Versions

Les commandes de mise à niveau citées plus bas (`sync-tags`, `sync-titles`, `sync-links`, `sync-entities`) ont été retirées après la v0.17.0 : toutes les bases avaient été migrées.

## v0.95.0 : fusionner une copie dans sa note (15 nov. 2026)

- L'historique liste le texte actuel comme sa version la plus récente : toute note, même jamais modifiée ou tout juste importée, peut donc être copiée en une nouvelle note.
- Une copie faite depuis l'historique se souvient de sa note d'origine : **Fusionner dans la note d'origine** y rapporte ses changements ligne à ligne ; les lignes changées des deux côtés ouvrent la fenêtre **Conflits** (**Garder la copie**, **Garder l'origine**, **Les deux**), qu'on peut annuler sans rien enregistrer. L'ancien texte de l'original reste dans son historique.
- Le serveur dit seul quelle formule donne quelle fonctionnalité.

## v0.94.0 : une recherche mieux classée (15 nov. 2026)

- Une recherche liste d'abord les notes dont le titre contient le texte, puis celles dont un titre de section le contient, puis les plus citées (rétroliens de notes non supprimées), les plus récemment modifiées, et enfin par chemin. Aussi rapide qu'avant à 50 000 notes.
- La formule se choisit dans Réglages > Général, avec le tableau des formules ; la section Mode avancé disparaît.

## v0.93.0 : chercher et remplacer, jetons d'API (15 nov. 2026)

- **⌘F** dans une note cherche et remplace (occurrences surlignées, compteur, remplacer une ou toutes).
- Depuis la palette ⌘K, **Remplacer dans toutes les notes** (formule **Ultra**), après confirmation du nombre exact de notes et d'occurrences ; les notes verrouillées restent telles quelles, chaque note changée garde une version de son texte d'avant.
- Le serveur refuse les fonctions d'une formule que le compte n'a pas (historique, liens cassés, fichiers, dossiers intelligents, remplacement dans toutes les notes).
- Page Compte : jetons d'API, pour un script ou un agent, créés avec un nom et une durée, affichés une seule fois, révocables.

## v0.92.0 : liens cassés plus rapides (14 nov. 2026)

- Les liens cassés vérifient les titres de `[[Note#Titre]]` à partir de l'index des notes, sans les ouvrir.

## v0.91.0 : la CLI devient un client de l'API (14 nov. 2026)

- La CLI `notes` et le MCP passent par l'API du serveur, sans accès direct à la base ; les commandes d'administration sont dans le binaire serveur `notes-server`. Détails dans le README.

## v0.90.0 : des listes plus rapides, formule Ultra, barre latérale à la carte (14 nov. 2026)

- Une recherche, une recherche enregistrée et une page de tag n'ouvrent que les notes de la page affichée ; les notes récentes répondent en 34 ms au lieu de 3,4 s ; les réponses de 2 Ko ou plus sont compressées.
- Nouveau réglage (Apparence) : le nombre de notes aux mêmes tags montrées autour d'une note, 20, 50 (par défaut), 100 ou toutes, les autres étant comptées avec des liens vers leurs tags.
- Le premier affichage du graphe d'un gros compte (plus de 6 000 notes) part d'un échantillon de 3 000 notes.
- Nouvelle formule **Ultra**, au-dessus de Standard et Avancé (Réglages > Mode avancé).
- Réglages > Apparence > **Navigation** : les listes de la barre latérale (favoris, épinglées, récentes, dossiers, dossiers intelligents, tags) s'affichent ou se masquent, et en formule Avancé se réordonnent par glisser-déposer ; masquer les dossiers est Ultra. Le choix suit le compte sur tous les appareils.
- Les tuiles d'une page de tag montrent les dates de leurs notes, comme un dossier.
- Un snippet peut partir du texte d'une note existante (« Depuis une note… » dans sa fenêtre, Réglages > Éditeur).

## v0.89.3 : recherche, liens et import rapides à 50 000 notes (14 nov. 2026)

- Une recherche répond en 10 ms au lieu de 0,6 à 1,7 s, créer une note en 20 ms, importer 1 000 notes en 33 s au lieu d'environ 15 min, les liens cassés en 0,6 s au lieu de 7 s. Chaque note garde un index de ses morceaux de texte et des titres que ses `[[liens]]` attendent ; une base mise à jour s'indexe une fois au démarrage du serveur.
- Le menu `[[` interroge le serveur à mesure qu'on tape, sans télécharger la liste de toutes les notes.

## v0.89.2 : le graphe complet plus léger (14 nov. 2026)

- Le graphe complet répond en environ 260 ms et 3,2 Mo sur 50 000 notes.

## v0.89.1 : un réglage du compte n'est plus perdu (14 nov. 2026)

- Correction : un réglage du compte modifié n'est plus perdu quand un composant se remonte.

## v0.89.0 : des listes lues par pages (14 nov. 2026)

- La page d'un tag, la recherche et les recherches enregistrées lisent leurs notes par pages et ne dessinent que les lignes visibles.

## v0.88.0 : mot de passe oublié (14 nov. 2026)

- Un admin réinitialise le mot de passe d'un compte depuis Réglages > Utilisateurs : le nouveau mot de passe s'affiche une seule fois et les appareils du compte sont déconnectés.

## v0.87.0 : des dossiers par pages (14 nov. 2026)

- Un dossier liste ses éléments par pages, dans une liste qui ne dessine que les lignes visibles ; l'ouvrir est plus rapide.
- Réglages > Données > Stockage montre le nombre de notes et leur taille.
- **Importer** est dans la palette ⌘K.
- Passer d'une note à une autre garde les notes liées et le graphe du panneau jusqu'à la lecture de la nouvelle.
- Inscription libre : une même adresse attend de plus en plus longtemps après chaque compte créé (au bout de quatre, le serveur répond 429 avec Retry-After).

## v0.86.0 : un jeton de session pour un agent hébergé (14 nov. 2026)

- Un agent qui ne peut pas se connecter là où il tourne (un conteneur, un agent hébergé) reçoit sa session par la variable `NOTES_SESSION`, qui passe avant le fichier de session. `notes login --print-token` crée une session à part et n'affiche que son jeton. Ce jeton ouvre le compte entier : il ne va dans aucun fichier de configuration versionné. Voir [Agents](Agents).
- Correction : la barre latérale ne charge plus tout le contenu des dossiers pour afficher l'arbre.
- Correction : choisir la langue d'un bloc de code laisse le curseur dans l'éditeur.

## v0.85.0 : le graphe placé par le serveur (14 nov. 2026)

- Le serveur calcule la disposition du graphe et la garde : tous les appareils voient le même graphe, et un compte de 50 000 notes s'affiche en quelques secondes la première fois, en moins d'une seconde ensuite.

## v0.84.0 : un agent qui touche aussi aux fichiers et à l'historique (14 nov. 2026)

- Un agent lit l'historique des versions d'une note, ses liens, rétroliens et les liens cassés du compte, lit et joint des fichiers, exporte et importe des notes, renomme ou supprime un tag. Les outils sont regroupés par domaine, pour lui coûter moins de contexte.

## v0.83.0 : un graphe qui tient 50 000 notes (14 nov. 2026)

- Les **tags deviennent des points du graphe**, reliés à leurs notes, au lieu de traits entre notes qui les partagent.
- Le graphe se dessine sur un canvas : seul ce qui est à l'écran est tracé, les titres apparaissent selon le zoom, la note survolée et ses voisines passent devant.
- Sa disposition est gardée : une nouvelle visite le montre aussitôt, une modification ne replace que ce qui a changé.

## v0.82.2 : ouvrir une note sans charger le graphe (14 nov. 2026)

- Correction : ouvrir une note ne télécharge plus tout le graphe, seulement ses voisines.

## v0.82.0 : dossiers intelligents (13 nov. 2026)

- Les recherches enregistrées deviennent des **dossiers intelligents**, créés depuis le menu de création de la racine et affichés sous les dossiers avec leur propre icône, réordonnés par glisser-déposer.

## v0.81.0 : recherches enregistrées, liens d'invitation, version du serveur (13 nov. 2026)

- Mode avancé : des **recherches enregistrées**, dossiers virtuels de la barre latérale rejoués à chaque ouverture (tags, dates, texte, dossiers inclus ou exclus).
- Réglages > Utilisateurs remontre le lien de chaque invitation en cours.
- Réglages > Général montre la version du serveur à un admin.

## v0.80.0 : confier ses notes à un agent (13 nov. 2026)

- Un agent (Claude, Codex…) cherche, lit, écrit, range et met à la corbeille les notes du compte connecté à la CLI, par le serveur MCP `notes mcp`. Voir [Agents](Agents).

## v0.79.0 : création de compte depuis l'app (13 nov. 2026)

- La page de connexion propose **Créer un compte** : sur invitation d'un admin (lien à usage unique, valable 7 jours) ou librement si le serveur l'autorise. On y choisit son propre nom et son mot de passe.
- **Réglages > Utilisateurs** (compte admin seulement) : la liste des comptes du serveur (recherche, suppression après confirmation), et les invitations en cours avec leur lien à copier et une **Révoquer**.

## v0.78.1 : le multi-curseur du mode source sur tous les systèmes (13 nov. 2026)

- Correction : Ctrl+G (ajouter le curseur suivant) répond sur Windows et Linux, pas seulement sur un Mac.

## v0.78.0 : mode source en CodeMirror, listes de la barre latérale dans les réglages (13 nov. 2026)

- Le **mode source** devient un éditeur CodeMirror : multi-curseur (Ctrl+G ajoute le curseur suivant, Ctrl+Shift+G le retire, Ctrl+D sous Safari), et sa propre recherche-remplacement (Ctrl+F), habillée dans le style de l'app.
- **Réglages > Apparence** choisit d'afficher ou non les listes **Favoris**, **Épinglées** et **Récentes** de la barre latérale.
- Les listes de la barre latérale deviennent des sous-options d'une ligne **Navigation** dans les réglages.

## v0.77.0 : partager et exporter une note depuis son menu (12 nov. 2026)

- Le menu d'une note (clic droit, ou le menu de sa carte) propose **Partager** et **Exporter**, en plus de ses entrées déjà là.
- Correction : un gros import s'écrit sur le disque au lieu d'être gardé en mémoire, pour ne plus épuiser la mémoire du serveur.

## v0.76.7 : image illisible signalée sur la page Compte (12 nov. 2026)

- Correction : un avatar que le navigateur ne peut pas lire est signalé au lieu d'échouer en silence.
- Correction : changer la langue d'un bloc de code le redessine aussitôt.
- La fenêtre d'un snippet a son mode source, et n'explique plus elle-même ce qu'est un snippet.

## v0.76.6 : une formule gardant son `$` échappé (12 nov. 2026)

- Correction : une formule qui contient un `$` échappé (`\$`) n'est plus détruite au prochain enregistrement de la note.

## v0.76.5 : plus de liste de fichiers sans index (12 nov. 2026)

- Correction : le serveur web ne répond plus la liste des fichiers d'un répertoire qui n'a pas d'`index.html`.
- Un snippet s'écrit maintenant dans l'éditeur de la note lui-même, dans sa fenêtre.

## v0.76.4 : un fichier envoyé pendant qu'on quitte la note n'est plus perdu (12 nov. 2026)

- Correction : quitter une note pendant l'envoi d'un fichier ne le perd plus en silence.

## v0.76.3 : une pièce jointe cassée ouvre un onglet au lieu de casser la note (12 nov. 2026)

- Correction : cliquer sur le lien d'une pièce jointe cassée ouvre un nouvel onglet avec l'erreur, au lieu de remplacer la note par l'erreur de l'API.

## v0.76.2 : dupliquer une ancienne version garde ses tags (12 nov. 2026)

- Correction : faire une nouvelle note depuis une ancienne version garde les tags de cette version, pas ceux du texte actuel.

## v0.76.1 : importer un dossier garde ses pièces jointes (12 nov. 2026)

- Correction : importer un dossier garde les PDF, les fichiers audio et vidéo qu'il contient, pas seulement les notes et les images.

## v0.76.0 : barre d'outils tactile, le menu [[ propose les notes proches (12 nov. 2026)

- Sur un écran tactile, la barre d'outils de l'éditeur gagne **Annuler** et **Rétablir** (où il n'y a pas de Ctrl+Z), et un bouton pour importer une image ou un fichier, depuis l'appareil photo sur un téléphone.
- En mode avancé, taper `[[` propose d'abord les notes qui partagent le plus de tags avec la note ouverte.
- Le mode clair, sombre ou système se choisit par trois onglets avec icône, comme la formule ; sous la largeur d'un téléphone, les onglets et un bouton de réglage ne gardent que leur icône, leur texte restant lisible par un lecteur d'écran.
- Sur un téléphone, les groupes de la barre d'outils (titres, styles, blocs) se replient chacun dans un seul menu.
- Un diagramme ou une formule en cours d'écriture est un seul encadré, le code au-dessus et le dessin dessous ; son erreur s'affiche dans ce même encadré gris plutôt qu'à la place de la note.
- Correction : un bloc de code sans langage n'est coloré que si la détection est sûre, pour ne plus confondre `dd` avec du bash ou une phrase avec du Kotlin.
- Le bandeau d'un encadré est sur la même ligne que son libellé.

## v0.75.2 : barre d'outils tactile, langage d'un bloc de code (10 nov. 2026)

- La barre d'outils de l'éditeur gagne, sur un écran tactile : **Tout sélectionner** (où il n'y a pas de Ctrl+A), un bouton pour vider la note (une fois confirmé), et un bouton bloc de code à côté de la citation.
- Un menu au-dessus d'un bloc de code choisit son langage, Mermaid compris, et transforme un bloc LaTeX en formule.
- Correction : transformer un bloc de code en formule le demande d'abord, code déjà rempli, pour qu'un bloc vide ne disparaisse plus.
- Correction : un diagramme ou une formule cassée montre son erreur dans un encadré rouge plutôt que comme texte de la note ; en cours d'écriture, l'encadré est gris.
- Correction : sur un écran étroit, la ligne d'un réglage passe à la ligne au lieu d'écraser son libellé dans une colonne verticale.

## v0.75.1 : copier-coller sur téléphone (10 nov. 2026)

- Correction : un appui long dans une note ouvre le menu natif copier-coller du téléphone, plus le menu du clic droit de l'app.
- Correction : la barre d'outils de l'éditeur défile toute seule sur un écran étroit, plus toute la note.
- Correction : plus de bouton mode focus inutile sous la largeur où la barre latérale est déjà un tiroir.

## v0.75.0 : les réglages s'enregistrent sur une base plus ancienne (10 nov. 2026)

- Correction : les réglages s'enregistrent de nouveau sur une base faite par une version plus ancienne de Notes : les colonnes qui manquent sont ajoutées au démarrage du serveur, sans rien à faire.

## v0.74.0 : Stockage et Liens chargés depuis une autre section (9 nov. 2026)

- Correction : en mode avancé, les sections **Stockage** et **Liens** des réglages se chargent bien quand on y arrive depuis une autre section, pas seulement en entrant directement sur elles.

## v0.73.0 : formules sur plusieurs lignes, diagrammes dans les notes incluses (9 nov. 2026)

- Une formule en bloc s'écrit sur plusieurs lignes dans son encadré.
- Un diagramme Mermaid s'affiche aussi dans une note incluse par `![[Note]]`.
- Le menu `/` insère une formule ou un diagramme, à côté des titres, listes et encadrés.
- La section **Stockage** rejoint la section **Données** des réglages, à côté de l'export, l'import et la corbeille.

## v0.72.0 : diagrammes Mermaid et formules LaTeX (9 nov. 2026)

- Un bloc de code `` ```mermaid `` se dessine en diagramme, son code restant visible tant que le curseur y est.
- Les formules LaTeX, `$en ligne$` et `$$en bloc$$`, se dessinent avec KaTeX (chargé à la demande) ; un clic sur une formule rouvre son code à modifier.

## v0.71.0 : inclure une seule section d'une note (9 nov. 2026)

- `![[Note#Titre]]` inclut seulement cette section de la note, pas la note entière.
- Les tableaux et les encadrés d'une note incluse se dessinent, au lieu de rester en texte brut.
- Le tableau comparatif des réglages liste désormais toutes les fonctionnalités de l'app, les fonctionnalités de base comprises, avec un groupe **Données**.

## v0.70.1 : la barre Stockage pour tous, la liste en mode avancé (9 nov. 2026)

- La section **Stockage** montre la barre d'occupation par type de fichier à tous les comptes ; la liste détaillée des fichiers, par pages de 20, reste réservée au mode avancé.

## v0.70.0 : fichiers manquants dans la section Liens (9 nov. 2026)

- La section **Liens** des réglages liste aussi les fichiers qu'une note cite mais que le serveur n'a plus.
- Un lien ambigu (plusieurs notes du même titre) se voit directement dans la note, pas seulement dans les réglages.

## v0.69.0 : la section Stockage des réglages (9 nov. 2026)

- Nouvelle section **Stockage** dans les réglages : l'espace utilisé sur le serveur et le nombre de fichiers, par type (images, documents, sons, vidéos) en mode avancé.

## v0.68.0 : écrire une inclusion ou un lien proprement (9 nov. 2026)

- Taper `![[` propose les notes à inclure, comme `[[` propose les notes à lier.
- Une inclusion au milieu d'une phrase s'affiche en lien, sur le fond d'un bloc de code ; le titre de la note incluse ne s'affiche qu'une fois.
- Correction : un `[[lien]]` tapé à la main ne garde plus de crochets autour de lui une fois résolu.

## v0.67.0 : les pièces jointes suivent l'import et l'export (9 nov. 2026)

- Importer un dossier ou un zip transforme en pièces jointes les fichiers que ses notes citent en lien ou en `![[inclusion]]`.
- Correction : un document Office exporté garde l'extension de son nom (`.docx`…), pas `.zip`.

## v0.66.0 : joindre un PDF, un zip, un son ou une vidéo (9 nov. 2026)

- Une note peut citer un PDF, un zip, un son ou une vidéo : le fichier est joint, cité comme un lien qui le télécharge.

## v0.65.0 : inclure une note dans une autre (9 nov. 2026)

- `![[Note]]` affiche cette note, en lecture seule, sous le lien qui la désigne.

## v0.64.0 : titre manquant signalé dans les Liens (9 nov. 2026)

- La section **Liens** des réglages liste un `[[Note#Titre]]` dont la note visée n'a pas ce titre.

## v0.63.0 : lier un titre de la note elle-même (9 nov. 2026)

- `[[#Titre]]` relie un titre de la note elle-même ; le clic y fait défiler la note.
- Dans l'historique, **Comparer**, **Nouvelle note depuis cette version** et **Restaurer** deviennent des icônes avec une bulle d'aide.
- **Nouvelle note depuis cette version** crée une note à côté, avec le texte et les tags de cette version.

## v0.62.0 : le rétrolien montre sa ligne (9 nov. 2026)

- Un rétrolien montre la ligne de la note qui contient le lien, comme un résultat de recherche.

## v0.61.0 : liens cassés et ambigus dans les réglages (9 nov. 2026)

- Les réglages listent les liens cassés et ambigus de toutes les notes ; un lien en attente affiche lequel des deux il est.

## v0.60.1 : tests du conflit à deux appareils (9 nov. 2026)

- Rien ne change à l'usage : un test de bout en bout à deux appareils vérifie la fusion par lignes, et qu'une note verrouillée ailleurs propose bien de recharger.

## v0.60.0 : exporter un dossier ou une sélection (9 nov. 2026)

- Un dossier, ou une sélection de notes et de dossiers, s'exporte seul en zip, avec ses sous-dossiers et ses images.

## v0.59.0 : une version par séance d'écriture, sans limite (9 nov. 2026)

- L'historique garde une version par séance d'écriture (une pause de 15 minutes la clôt), au moins une par heure, et ne jette plus les versions au-delà de 50.
- Les blocs de code sont colorés selon leur langage pour tous les comptes, ce n'est plus réservé au mode avancé.
- La **formule** du compte (Standard ou Avancé) se choisit dans des onglets, plus un simple interrupteur.

## v0.58.0 : fusion après un conflit (9 nov. 2026)

- Après un conflit entre appareils, les deux textes fusionnent ligne à ligne ; les passages changés aux deux endroits sont demandés dans une fenêtre, un par un.
- Une version de l'historique se compare au texte actuel de la note.

## v0.57.0 : lier un titre d'une autre note (9 nov. 2026)

- `[[Note#Titre]]` relie un titre précis d'une note et ouvre la note à cet endroit. Taper `#` après le nom d'une note dans le menu `[[` propose ses titres ; le lien suit ce titre même s'il est renommé, et l'export l'écrit de nouveau `[[Note#Titre]]`.

## v0.56.0 : le texte d'un conflit reste dans l'historique (9 nov. 2026)

- Après un conflit, **Recharger** garde le texte qu'on avait tapé dans l'historique de la note, plus seulement dans le presse-papier.

## v0.55.7 : l'historique ne relit plus en boucle (9 nov. 2026)

- Correction : le panneau d'historique ne relit les versions que quand une nouvelle peut exister, plus toutes les 30 secondes pendant qu'on écrit.

## v0.55.6 : les images d'une ancienne version restaurée (9 nov. 2026)

- Correction : les images qu'une ancienne version cite sont gardées ; la restaurer après le délai de la corbeille ne donne plus des images cassées.

## v0.55.5 : les derniers mots avant le verrouillage du téléphone (8 nov. 2026)

- Correction : si les derniers mots tapés avant que le téléphone se verrouille n'arrivent pas à partir, ils restent en attente et repartent une fois la connexion ou le serveur revenus.
- Correction : du code en ligne qui termine une ligne ne continue plus sur la suivante après Entrée, pour qu'un ` ``` ` juste après fasse bien un bloc de code.

## v0.55.4 : restaurer une version garde celle qu'elle remplace (8 nov. 2026)

- Correction : restaurer une version garde dans l'historique le texte qu'elle remplace, même dans les 5 minutes qui suivent la dernière version.

## v0.55.3 : déplacer une note ne bloque plus son édition (8 nov. 2026)

- Correction : déplacer une note depuis un autre appareil ne touche plus à sa version ; un éditeur resté ouvert sur elle continue d'enregistrer.

## v0.55.2 : un import interrompu ne laisse plus de fichiers orphelins (8 nov. 2026)

- Correction : un import ou l'envoi d'une image coupé par le téléphone retire les fichiers déjà envoyés dans le stockage.

## v0.55.1 : les grandes images sur une connexion lente (8 nov. 2026)

- Correction : une grande image s'affiche même sur une connexion lente, sans plus être coupée après 30 secondes.

## v0.55.0 : mode avancé, export qui échoue proprement (8 nov. 2026)

- Le **mode Pro** s'appelle désormais le **mode avancé** : une interface plus dense, pas une formule payante.
- Correction : un export qui échoue en cours de route s'affiche comme échoué, au lieu d'être gardé comme un zip terminé mais cassé.

## v0.54.2 : tailles d'images (8 nov. 2026)

Regroupe les versions v0.52.0 à v0.54.2.

- Un clic sur une image dans une note propose sa taille : **Taille d'origine**, **Petite**, **Moyenne** ou **Grande**, qui prend toute la largeur de la note. La taille est écrite dans le markdown (`![image](… "small")`).
- Le menu au-dessus d'une image ou d'un lien suit le défilement de la note et reste visible le long d'une grande image.
- Un vault Obsidian importé garde la largeur de ses images `![[image.png|300]]` : jusqu'à 300 px elles deviennent petites, jusqu'à 600 px moyennes, au-delà elles gardent leur taille d'origine.
- L'import accepte un dossier **déposé** dans la zone, avec son arborescence, et plus seulement choisi.
- Connexion : des essais envoyés en même temps attendent eux aussi après de mauvais mots de passe.

## v0.51.0 : historique des versions, mode source pour tous (8 nov. 2026)

- Chaque note garde ses anciennes versions : quand son texte change, l'ancien est conservé, au plus une fois toutes les 5 minutes (les 50 dernières). La table `note_versions` est créée au démarrage du serveur.
- En mode Pro, l'**historique** s'affiche dans le panneau de contexte, repliable comme les notes liées (sur téléphone, sous le texte) : un clic sur une version l'affiche, **Restaurer cette version** remet son texte dans la note.
- Le **mode source** n'est plus réservé au Pro : le bouton en bas de la note montre son markdown en texte brut pour tous.
- Les notes liées du panneau perdent leur lien « Voir le graphe », déjà offert par le mini-graphe en dessous.

## v0.50.0 : recharger après un conflit entre appareils (8 nov. 2026)

- Quand une note a changé sur un autre appareil, le message propose **Recharger** : ton texte est copié dans le presse-papier, puis la note est relue telle qu'enregistrée ailleurs. Si la copie échoue, rien n'est rechargé.

## v0.49.0 : images d'un vault Obsidian importées (8 nov. 2026)

- Un vault Obsidian importé garde ses images écrites `![[image.png]]` : l'image est retrouvée par son nom, où qu'elle soit dans le vault.
- Le cadenas d'une note verrouillée s'affiche aussi après son titre dans la recherche et sur la page Rechercher.

## v0.48.15 : enregistrement vérifié en quittant la page (8 nov. 2026)

- Rien ne change à l'usage : les scénarios où l'on quitte une note après avoir écrit sont maintenant vérifiés, y compris la création d'une nouvelle note et la mise à la corbeille d'une note vidée.

## v0.48.14 : le cadenas suit la note dans la navigation (8 nov. 2026)

- Une note verrouillée montre désormais son cadenas dans **Épinglées**, **Récentes** et les résultats de **Rechercher**, pas seulement dans son dossier.

## v0.48.13 : édition en ligne de commande plus sûre (8 nov. 2026)

- Rien ne change dans l'application web.

## v0.48.12 : les dernières frappes d'une grande note vérifiées (8 nov. 2026)

- Rien ne change à l'usage : l'envoi des derniers mots d'une note de plus de 64 Ko quand l'app passe en arrière-plan est maintenant vérifié.

## v0.48.11 : dossier supprimé, message clair (8 nov. 2026)

- Créer ou déplacer une note ou un dossier vers un dossier déjà dans la corbeille est refusé avec une explication en français, au lieu de laisser l'élément partir avec ce dossier supprimé.

## v0.48.10 : rien ne se crée dans la corbeille (8 nov. 2026)

- Une note ou un dossier ne peut plus être créé dans un dossier déjà dans la corbeille : il n'est plus perdu avec son parent.

## v0.48.9 : verrouiller le téléphone après avoir écrit (8 nov. 2026)

- Rien ne change à l'usage : l'enregistrement des derniers mots juste avant que l'iPhone se verrouille est maintenant vérifié.

## v0.48.8 : limite de taille des notes expliquée (8 nov. 2026)

- Une note trop longue affiche maintenant « La note est trop longue (10 Mo au plus) » en français, au lieu d'un message technique.

## v0.48.7 : limite d'import expliquée (8 nov. 2026)

- Un import trop gros donne son explication dans la langue du compte : 200 Mo au plus, ou 400 Mo une fois le zip décompressé.

## v0.48.6 : grandes photos depuis le téléphone (8 nov. 2026)

- Une grande photo envoyée depuis le téléphone ne tombe plus en échec après 30 secondes.

## v0.48.5 : une note ne se montre qu'une fois dans la barre latérale (8 nov. 2026)

- Une note épinglée ne se répète plus dans **Récentes** : elle apparaît une seule fois, et son état ouvert ne s'allume qu'à cet endroit.

## v0.48.4 : navigation plus sûre dans le graphe (8 nov. 2026)

- Depuis une note ou son panneau de contexte, **Voir le graphe** ouvre le graphe complet sur cette note. Son chemin reste visible en bas pour revenir à son dossier.
- Quitter une note du mini-graphe pendant que sa fiche se ferme ne provoque plus d'erreur.

## v0.48.3 : un dossier qui contient un zip s'importe (8 nov. 2026)

- Un dossier choisi avec **Choisir un dossier** qui contient un zip (`attachments/backup.zip` dans un vault) ne grise plus le bouton **Importer** : le zip est laissé hors de la liste, comme le serveur l'aurait ignoré, et les notes et images du dossier s'importent.

## v0.48.2 : les zips du Finder s'importent proprement (8 nov. 2026)

- Un zip fait avec « Compresser » dans le Finder s'importe sans son dossier caché `__MACOSX` : il ne crée plus de dossier `__MACOSX` vide, et un deuxième zip du Finder importé au même endroit n'est plus refusé à cause de lui.

## v0.48.1 : deux fichiers de même nom à l'import (8 nov. 2026)

- Deux fichiers de même nom ajoutés un par un à l'import (deux `README.md` venus de dossiers différents) ne donnent plus une seule note sans prévenir : la fenêtre affiche « Deux fichiers s'appellent README.md : retirez-en un ou importez leurs dossiers. » et le bouton **Importer** reste grisé. Avec **Choisir un dossier**, leurs chemins diffèrent et tout s'importe.

## v0.48.0 : le cadenas dans le dossier, le comparatif du mode Pro (8 nov. 2026)

- Une note verrouillée se voit dans son dossier : un petit cadenas sur sa carte en grille, et à côté de son titre en liste.
- **Réglages > Mode Pro** compare Standard et Pro dans un tableau, fonctionnalité par fonctionnalité (Affichage, Édition, Navigation), avec le mode actuel marqué. Le verrouillage d'une note y figure, inclus dans les deux.

## v0.47.1 : une note restée ouverte n'écrase plus l'autre appareil (8 nov. 2026)

- Une note restée ouverte sur un appareil (la tablette depuis le matin) n'efface plus ce qui a été écrit depuis sur un autre (le téléphone) : le serveur refuse son texte, et l'app affiche « La note a changé sur un autre appareil : copie ton texte puis recharge la page, il n'est plus enregistré. ». Elle n'enregistre plus rien ensuite : copier ce qu'on venait de taper, recharger, puis le recoller.

## v0.47.0 : verrouiller une note en lecture seule (8 nov. 2026)

- Le **cadenas** en bas d'une note la verrouille en lecture seule : l'éditeur et le mode source ne font plus que lire, et le serveur refuse toute modification de son texte tant qu'elle n'est pas déverrouillée. Pour tous les comptes, sans le mode Pro.

## v0.46.0 : importer des fichiers .md ou un dossier (8 nov. 2026)

- **Réglages > Données > Importer** ouvre une fenêtre : le dossier de destination, puis un zip comme avant, ou des fichiers `.md` et leurs images déposés ou choisis, ou un dossier entier (**Choisir un dossier**), dont les sous-dossiers deviennent des dossiers. Plus besoin de zipper ses notes avant de les importer.

## v0.45.1 : tableaux et encadrés gardés sans le mode Pro (8 nov. 2026)

- Sans le mode Pro, modifier une note n'abîme plus ses tableaux ni ses encadrés (`> [!note]` restait écrit `> \[!note\]`) : ceux écrits avec la CLI, importés ou créés en mode Pro s'affichent et se gardent pour tous. Seule leur insertion (menu `/`, barre du tableau) reste réservée au mode Pro.

## v0.45.0 : renommer la note depuis la palette (8 nov. 2026)

- Mode Pro : la palette **⌘K** propose **Renommer** pour la note affichée. Le nouveau nom s'écrit dans son premier titre, ou dans un titre ajouté en haut si elle n'en a pas, et l'éditeur comme le mode source le montrent aussitôt.

## v0.44.2 : mode source sans plan ni compteur (8 nov. 2026)

- Mode Pro : en mode source, le plan du panneau de contexte et le compteur de mots ne sont plus affichés (ils restaient figés sur le texte d'avant).
- Un test de bout en bout (dossier en double refusé) ne lit plus deux fois le message de la notification.

## v0.44.1 : tests du panneau de contexte (8 nov. 2026)

- Rien ne change à l'usage : le panneau de contexte du mode Pro (plan, notes liées et rétroliens, mini-graphe, mode focus) est maintenant vérifié par un test de bout en bout.

## v0.44.0 : mode source (8 nov. 2026)

- En mode Pro, le bouton **Mode source** en bas d'une note (à côté du mode focus) montre son markdown en texte brut. Ce qu'on y tape s'enregistre comme dans l'éditeur, et l'éditeur repart de ce texte quand on rappuie sur le bouton.
- Dans Safari, les flèches du menu `/` gardent le focus dans le menu : une touche ne renvoie plus dans le texte.

## v0.43.0 : palette ⌘K étendue (8 nov. 2026)

- En mode Pro, la palette **⌘K** propose **Déplacer vers…** pour la note ou le dossier affiché (on cherche le dossier d'arrivée par son chemin), **Renommer** pour le dossier ou le tag affiché, et **Changer de thème**, le thème actuel coché. Une note se renomme toujours par sa première ligne.
- Un second `/` tapé dans le menu `/` s'écrit (`//`) et ferme le menu.

## v0.42.1 : menu / au clavier (8 nov. 2026)

- Dans le menu `/`, **Retour arrière** efface le `/` et ferme le menu, comme dans le texte.
- Un deuxième `/` tapé dans le menu s'écrit (`//`) et ferme le menu.
- Les flèches gardent le focus dans le menu sous Safari, sous-menus compris : il ne retombe plus dans l'éditeur.
- Les lettres tapées dans le menu `/` ou celui du clic droit ne déclenchent plus les raccourcis de la page (`/` la palette, `N` une note, `T` les snippets).
- Inclus aussi : en mode Pro, la palette (⌘K) déplace la note ou le dossier ouvert, renomme le dossier ou le tag, change de thème.

## v0.42.0 : menu / en sous-menus (8 nov. 2026)

- En mode Pro, taper `/` ouvre un menu sous le curseur, rangé en sous-menus : **Titres** (1 à 3), **Listes** (à puces, numérotée, tâches) et **Encadrés** (note, astuce, attention, danger), à côté de texte, citation, bloc de code, séparateur et tableau. Le clic droit ouvre exactement le même menu.
- On ne filtre plus le menu en tapant la suite (`/titre`) : on s'y déplace à la souris, aux flèches ou par la première lettre d'une entrée. Le choix efface le `/` ; **Échap** le laisse dans le texte.
- Une touche tapée dans le menu `/` ou celui du clic droit reste pour le menu (`t` n'ouvre plus les snippets).
- Dans un bloc de code, `/` reste du texte : le menu ne s'ouvre pas.
- Le type d'un encadré, affiché au-dessus, suit la langue du compte : NOTE, ASTUCE, ATTENTION, DANGER en français. Le markdown ne change pas (`> [!tip]`).

## v0.41.2 : tests des commandes de compte (8 nov. 2026)

- Rien ne change dans l'application : de nouveaux tests vérifient que les commandes de compte de la ligne de commande (connexion, création de compte, réinitialisation du mot de passe, changement de secret, déconnexion, vidage du compte) lisent bien leurs arguments et le mot de passe, saisi deux fois ou passé sur l'entrée standard, et affichent leur message ou leur erreur ; le vidage ne touche à rien tant que le nom tapé n'est pas exactement celui du compte.

## v0.41.1 : tests du mot de passe, du changement de secret et de Silo (8 nov. 2026)

- Rien ne change dans l'application : de nouveaux tests vérifient qu'après une réinitialisation l'ancien mot de passe est refusé, qu'un changement de `NOTES_SECRET` laisse les notes, les images et les tags lisibles (ou ne change rien s'il échoue en route), et que les fichiers passent bien par Silo.

## v0.41.0 : menu du clic droit (8 nov. 2026)

- En mode Pro, le clic droit (ou l'appui long) dans une note ouvre les commandes du menu `/` sur la ligne cliquée ; les quatre encadrés y sont rangés dans un sous-menu « Encadré ».

## v0.40.0 : compteur de mots, thèmes Tokyo Night et Vue (8 nov. 2026)

- En mode Pro, le pied de la note affiche son nombre de mots, mis à jour à la frappe.
- Deux thèmes de plus dans Réglages > Apparence : Tokyo Night (accent rouge) et Vue (accent menthe sur sarcelle foncé).

## v0.39.0 : encadrés (8 nov. 2026)

- En mode Pro, les encadrés d'Obsidian et GitHub (`> [!note]`, `> [!tip]`, `> [!warning]`, `> [!danger]`…) s'affichent en blocs colorés, et `/encadré` en insère un. Ils restent enregistrés tels quels, titre compris.

## v0.38.1 : épinglage et modification d'une note d'un seul coup en ligne de commande (8 nov. 2026)

- En ligne de commande, épingler une note en la modifiant suit la même règle que l'application : tout est enregistré, ou rien. Rien ne change dans l'application.

## v0.38.0 : blocs de code colorés (8 nov. 2026)

- En mode Pro, les blocs de code sont colorés selon leur langage (```go, ```js…), deviné quand le bloc n'en indique pas. Les couleurs suivent le thème.

## v0.37.1 : épinglage annulé si l'enregistrement échoue (8 nov. 2026)

- Un enregistrement refusé (tag ou titre invalide) n'épingle plus la note ou le dossier au passage : tout est enregistré, ou rien.

## v0.37.0 : tableaux (8 nov. 2026)

- En mode Pro, `/tableau` insère un tableau dans une note ; une barre au-dessus ajoute ou supprime lignes et colonnes. Il s'enregistre en tableau Markdown, lisible hors de l'application.

## v0.36.0 : commandes / dans l'éditeur (8 nov. 2026)

- En mode Pro, taper `/` dans une note ouvre un menu pour changer la ligne en titre, liste, tâches, citation, bloc de code ou séparateur.

## v0.35.6 : sauvegarde en une requête (8 nov. 2026)

- Chaque sauvegarde d'une note ne fait plus qu'un aller-retour avec le serveur au lieu de deux : la réponse de l'enregistrement suffit à mettre à jour les tags, les liens et le titre.

## v0.35.5 : fonctions Pro de l'éditeur dès l'ouverture (8 nov. 2026)

- Une note ouverte directement (rechargement, lien) attend que le compte soit chargé avant d'afficher l'éditeur : les fonctions de l'éditeur réservées au mode Pro y sont présentes dès le départ.

## v0.35.4 : panneau de contexte plus rapide (8 nov. 2026)

- En mode Pro, le panneau de contexte d'une note (voisins, liens, rétroliens) se charge plus vite : les chemins des dossiers ne sont plus lus qu'une fois par ouverture.

## v0.35.3 : éditeur en modules (8 nov. 2026)

- Rien ne change à l'usage : l'éditeur des notes est réorganisé en modules (mise en forme, liens, suggestions), pour accueillir plus simplement les prochaines fonctions du mode Pro (commandes slash, tableaux).

## v0.35.2 : réglages Données, mode système (8 nov. 2026)

- La durée de la corbeille et la suppression de toutes les données rejoignent la section **Données** des réglages, à côté de l'export et de l'import.
- En mode système, la barre latérale n'a plus de bouton clair / sombre : c'est le système qui décide.
- La page d'une section des réglages est réservée au mode Pro ; activer ou couper le mode Pro passe d'une présentation à l'autre.

## v0.35.1 : réglages Pro sans clignotement (8 nov. 2026)

- Correction : en mode Pro, les réglages s'ouvrent directement sur leur section et leur barre latérale, sans afficher d'abord la page simple.

## v0.35.0 : réglages en sections (8 nov. 2026)

- Les réglages sont rangés en sections : **Général**, **Apparence**, **Éditeur**, **Données**, **Mode Pro**.
- En mode Pro, la barre latérale devient le menu des réglages, avec une page par section.

## v0.34.0 (8 nov. 2026)

- Même commit que la v0.33.5, rien de plus. Les réglages en sections arrivent en v0.35.0.

## v0.33.5 : titre renommé partout (8 nov. 2026)

- Correction : une note renommée affiche son nouveau titre dans le graphe, les notes liées et les suggestions de `[[`, sans recharger la page.

## v0.33.4 : défilement au-dessus du mini-graphe (8 nov. 2026)

- La molette au-dessus du graphe du panneau fait défiler le panneau ; ⌘ (ou Ctrl) + molette zoome.

## v0.33.3 : icônes du mini-graphe (8 nov. 2026)

- Les icônes du graphe du panneau cachent les traits qui passent dessous.

## v0.33.2 : mini-graphe en bas du panneau (8 nov. 2026)

- Le graphe du panneau de contexte passe en bas. Chaque note y est une icône ; la survoler ouvre la même fiche que sur la page Graphe.

## v0.33.1 : mini-graphe à jour (8 nov. 2026)

- Correction : un `[[lien]]` ajouté ou retiré met à jour le graphe et les notes liées de la note.

## v0.33.0 : graphe des voisins (8 nov. 2026)

- Le panneau de contexte dessine le graphe de la note et de ses voisines : les notes qui partagent avec elle un `[[lien]]` ou un tag, et les liens entre elles.

## v0.32.0 : panneau de contexte (8 nov. 2026)

- En mode Pro, sur grand écran, un panneau à droite de la note affiche son **plan** (un clic sur un titre y mène) et ses **notes liées** : liens, rétroliens, mêmes tags. Elles quittent alors le pied de la note.
- Le mode focus cache le panneau.

## v0.31.0 : mode Pro, mode focus (8 nov. 2026)

- Un **mode Pro** s'active dans les Réglages. Il est rangé sur le compte (`PATCH /api/me`, `pro`) et suit d'un appareil à l'autre.
- Première fonction Pro : le **mode focus** ne laisse que la note à l'écran (bouton sous la note, ou ⌘.).
- Pour une base existante : `ALTER TABLE users ADD COLUMN IF NOT EXISTS pro boolean NOT NULL DEFAULT false`.

## v0.30.0 : cartes de lien (8 nov. 2026)

- Un lien web ou une adresse mail s'affiche en **hyperlien**, en **mini** carte ou en **large** carte, comme dans Apple Notes. Un clic sur le lien propose les trois tailles et « Ouvrir le lien ».
- Un nouveau lien, collé ou ajouté, est une mini carte. Une adresse mail tapée, collée ou donnée au bouton de lien devient un lien `mailto:`.
- La taille est le titre du lien markdown (`[Texte](https://… "mini")`) : la note reste du markdown lisible ailleurs. Aucun appel réseau : la carte montre le texte, le domaine et l'icône du site.

## v0.29.0 : titre de l'onglet (8 nov. 2026)

- L'onglet du navigateur affiche « Notes - <titre> » de la note, du dossier ou du tag ouvert.

## v0.28.8 : lien Graphe en haut (8 nov. 2026)

- Le lien **Graphe** est sous la recherche, en haut de la barre latérale, toujours visible.

## v0.28.7 : gros imports et exports (8 nov. 2026)

- Correction : un gros import ou export n'est plus coupé au bout de 30 s.

## v0.28.6 : purge des sessions (8 nov. 2026)

- Le serveur efface les sessions expirées à sa purge de chaque heure.

## v0.28.5 : attente par appareil derrière `tailscale serve` (8 nov. 2026)

- Quand l'API n'est publiée que sur la boucle locale, `notes serve` se fie à `X-Forwarded-For` sans réglage à penser.

## v0.28.4 : tests de déconnexion (8 nov. 2026)

- Tests : un appareil perdu reste déconnecté après l'expiration de sa session ou un changement de mot de passe.

## v0.28.3 : un mauvais mot de passe ne bloque que son appareil (8 nov. 2026)

- Correction : l'attente après plusieurs mauvais mots de passe ne bloque plus que l'appareil qui s'est trompé.

## v0.28.2 : la CI construit l'image (8 nov. 2026)

- La CI construit l'image du serveur et la lance : un Dockerfile cassé échoue avant la version.

## v0.28.1 : `go install` (8 nov. 2026)

- La CLI s'installe avec `go install github.com/cyril-fl/notes/notes-go@latest`. Voir le README de `notes-go`.

## v0.28.0 : noms des images chiffrés (8 nov. 2026)

- Les noms des images sont chiffrés à leur tour. Restent en clair : les dates et l'arborescence.

## v0.27.1 : tri des accents (8 nov. 2026)

- Les listes, la recherche et les tags trient les noms accentués à côté de leur lettre de base (`École` près de `Ecole`), et plus vite sur les gros comptes.

## v0.27.0 : image Docker, suggestions de tags (7 nov. 2026)

- Chaque version publie une image du serveur sur ghcr.io, lancée par `compose.prod.yaml`. Voir le README.
- `notes serve --web` sert aussi l'app web, sur la même origine que l'API.
- Taper `#` dans une note propose les tags existants.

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
