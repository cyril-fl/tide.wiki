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
| Lire | Le contenu d'une note, son chemin, ses tags ; le contenu d'un dossier ; la liste des tags |
| Écrire | Créer une note en markdown (son premier titre devient le titre, ses `#tags` ses tags), réécrire une note |
| Ranger | Créer un dossier, le renommer, déplacer une note ou un dossier |
| Supprimer | Mettre une note ou un dossier à la corbeille, voir la corbeille, en ressortir un élément |

Il passe par le même code métier que l'app et la CLI : une note qu'il crée reçoit son titre, ses tags
et ses liens exactement comme une note écrite à la main, et elle est chiffrée pareil.

Ce qu'il ne sait pas faire : toucher aux images et aux pièces jointes, à l'historique des versions,
au graphe, à l'export et à l'import, aux réglages du compte, et vider la corbeille pour de bon.

## Pour quel compte

L'agent n'a ni compte ni mot de passe : il agit pour le **compte connecté sur la machine où il
tourne**, celui de `notes login`. Une connexion, une seule fois, et l'agent en hérite.

Deux choses à savoir avant de s'en servir :

- **L'agent a tous les droits du compte**, y compris celui de mettre un dossier entier à la
  corbeille. Il n'y a pas encore de mode lecture seule ni de compte réservé aux agents.
- **Rien ne lui demande confirmation.** Un client qui fait valider chaque action avant de l'exécuter
  est la bonne façon de commencer, et une sauvegarde avant une grosse réorganisation reste utile.

Rien n'est perdu pour autant : une suppression passe par la corbeille, et une note réécrite garde son
texte précédent dans son historique. Mais la corbeille se vide d'elle-même passé le délai de
rétention du compte.

## Mettre en place

L'agent ne tourne pas dans l'app : c'est un client MCP (Claude Code, Claude Desktop…) qui lance
`notes mcp` sur une machine qui joint la base — en pratique le serveur, ou le poste depuis lequel la
CLI est déjà utilisée.

La mise en place, la déclaration chez le client et le détail des quinze outils sont dans
[MCP.md](https://github.com/cyril-fl/notes/blob/develop/notes-go/MCP.md), tenu à jour avec le code.
