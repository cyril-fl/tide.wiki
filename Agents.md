# Agents (MCP)

En plus de l'app web et de la CLI, les notes d'un compte peuvent être confiées à un **agent** : un
assistant comme Claude, qui cherche, lit, écrit et range les notes à la demande, en langage naturel.
« Retrouve ma note sur les impôts », « range mes notes de réunion de novembre dans
Travail/Réunions », « résume mes notes taguées `#recette` ».

C'est la commande `notes mcp` de la CLI qui rend ça possible. MCP est le protocole par lequel un
agent découvre les outils qu'on lui donne et les appelle. Ici, les outils, ce sont les notes.

## Ce qu'un agent peut faire

| Il sait | Détail |
|---|---|
| Chercher | Dans le titre et le contenu, avec la ligne trouvée ; les notes récentes ; les notes d'un tag |
| Lire | Le contenu d'une note, son chemin, ses tags ; le contenu d'un dossier ; la liste des tags ; l'historique des versions d'une note ; ses liens, rétroliens et notes de mêmes tags, et les liens cassés du compte ; les images (qu'il voit) et les pièces jointes |
| Écrire | Créer une note en markdown (son premier titre devient le titre, ses `#tags` ses tags), réécrire une note, joindre un fichier, importer des fichiers markdown |
| Ranger | Créer un dossier, le renommer, déplacer une note ou un dossier, renommer ou supprimer un tag, exporter en markdown |
| Supprimer | Mettre une note ou un dossier à la corbeille, voir la corbeille, en ressortir un élément |

Il passe par le même code métier que l'app et la CLI : une note qu'il crée reçoit son titre, ses tags
et ses liens exactement comme une note écrite à la main, et elle est chiffrée pareil.

Ce qu'il ne sait pas faire : lire le graphe complet (il en voit le voisinage note par note), toucher
aux réglages et aux comptes, et vider la corbeille pour de bon.

## Pour quel compte

L'agent n'a ni compte ni mot de passe : il agit pour le **compte connecté sur la machine où il
tourne**, celui de `notes login`. Une connexion, une seule fois, et l'agent en hérite.

Un agent qui ne peut pas se connecter là où il tourne (un conteneur, un agent hébergé) reçoit à la
place un jeton par la variable `NOTES_SESSION`. `notes login --print-token`, lancé sur une machine où
l'on peut se connecter, crée une session à part et affiche son jeton ; `notes logout` avec la même
variable la coupe, sans toucher à celle de la machine. Ce jeton ouvre le compte entier : il se garde
comme un mot de passe, dans les secrets de la plateforme de l'agent, jamais dans un fichier de
configuration partagé ou versionné.

Trois choses à savoir avant de s'en servir :

- **L'agent a tous les droits du compte**, y compris celui de mettre un dossier entier à la
  corbeille. Il n'y a pas encore de mode lecture seule ni de compte réservé aux agents.
- **Renommer ou supprimer un tag réécrit le texte des notes** qui le portent, sans passer par leur
  historique, comme depuis l'app.
- **Rien ne lui demande confirmation.** Un client qui fait valider chaque action avant de l'exécuter
  est la bonne façon de commencer, et une sauvegarde avant une grosse réorganisation reste utile.

Rien n'est perdu pour autant : une suppression passe par la corbeille, et une note réécrite garde son
texte précédent dans son historique. Mais la corbeille se vide d'elle-même passé le délai de
rétention du compte.

## Mettre en place

L'agent ne tourne pas dans l'app : c'est un client MCP (Claude Code, Claude Desktop…) qui lance
`notes mcp` sur une machine qui joint la base — en pratique le serveur, ou le poste depuis lequel la
CLI est déjà utilisée.

La mise en place, la déclaration chez le client et le détail des vingt-deux outils sont dans
[MCP.md](https://github.com/cyril-fl/notes/blob/develop/notes-go/MCP.md), tenu à jour avec le code.
