# Notes

Prise de notes en markdown, un peu à la manière d'Obsidian : des notes rangées dans des dossiers, reliées entre elles par leurs `#tags`.

Version actuelle : **v0.89.2**.

## Les pièces

| Pièce | Rôle | Doc |
|---|---|---|
| `notes-go` | CLI, API HTTP et serveur MCP en Go, sur PostgreSQL (ORM Bun) | [README](https://github.com/cyril-fl/notes/blob/develop/notes-go/README.md) |
| `notes-app` | Web app en Nuxt et Nuxt UI, sans serveur : le navigateur appelle l'API | [README](https://github.com/cyril-fl/notes/blob/develop/notes-app/README.md) |

La CLI, l'API et le serveur MCP partagent le même code métier : une règle (titre, tags, corbeille…) s'applique pareil des trois côtés.

Toute la stack se lance depuis la racine du repo avec `make up` et s'arrête avec `make down`.

## Pages

- [Application web](Application-web) : ce que fait l'app et comment s'en servir
- [Titres et tags](Titres-et-tags) : comment une note reçoit son titre, ses tags et ses liens
- [Agents](Agents) : confier ses notes à un agent, ce qu'il sait faire et pour quel compte
- [Thème](Thème) : choisir un thème, en ajouter un, les polices
- [Données](Données) : les tables de la base
- [Versions](Versions) : ce que chaque version a apporté

L'installation, les commandes de la CLI, les routes de l'API et la mise en place du serveur MCP sont dans les README, tenus à jour avec le code.
