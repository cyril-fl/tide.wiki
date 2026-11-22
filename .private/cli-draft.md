# Spécification de la CLI — Notes

## Objectif

La CLI est organisée autour des actions. Le verbe est la commande principale ;
le type d'objet à manipuler est indiqué par une option (`--note`, `--folder` ou
`--tag`).

Cette organisation évite de répéter le type d'objet dans chaque commande :

```text
scn add --note
scn add --folder
scn remove --note <id-or-path>
```

Les règles métier, le stockage et l'implémentation des interfaces interactives
ne sont pas définis dans ce document.

## Structure générale

```text
scn
├── add [--note | --folder | --tag] [options]
├── show [--note | --folder | --tag] [identifiant ou filtres]
├── update [--note | --folder | --tag] <id> [options]   # à définir
├── move [--note | --folder] <id> <destination>         # à définir
├── remove [--note | --folder | --tag] <id-or-path>
├── finder                                               # à définir
└── graph                                                # à définir
```

Les options de type sont mutuellement exclusives. Lorsqu'une action accepte
les notes et qu'aucune option de type n'est fournie, `--note` est implicite.
Cette valeur par défaut ne s'applique pas aux commandes qui ne peuvent pas
être interprétées sans type explicite.

## Actions

### `add`

Crée un objet. La cible par défaut est une note.

```text
scn add [--note] [--path <path>] [--title <title>] [--content <content>] [--tags <value>...]
scn add --folder [--path <path>] [--title <name>]
scn add --tag <value>
```

#### Ajout d'une note

Options :

* `--note` : sélectionne explicitement la cible note ; elle est implicite si
  aucune cible n'est donnée.
* `--path <path>` : chemin de la note. Si le chemin est absent, la note est
  créée à la racine (`root`).
* `--title <title>` : titre de la note.
* `--content <content>` : contenu initial de la note.
* `--tags <value>` : associe un ou plusieurs tags à la note créée.

Comportements :

* Si aucun titre ni contenu n'est fourni, un formulaire interactif est ouvert.
* Si le titre est absent mais que le contenu est fourni, le comportement est
  **à définir**.
* Si le contenu est absent mais que le titre est fourni, le comportement est
  **à définir** ; il peut notamment ouvrir le formulaire pour compléter la
  note.
* Un tag fourni avec `--tags` est associé à la note créée. La création ou la
  réutilisation du tag est **à définir**.

#### Ajout d'un dossier

Options :

* `--folder` : sélectionne la cible dossier.
* `--path <path>` : emplacement du dossier. Si le chemin est absent, le
  dossier est créé à la racine (`root`).
* `--title <name>` : nom du dossier.

Le nom du dossier est obligatoire. Si `--title` est absent, le comportement
est **à définir** : erreur ou ouverture d'un formulaire.

Les options `--content` et `--tags` avec `--folder` sont invalides et doivent
produire une erreur.

#### Ajout d'un tag

```text
scn add --tag <value>
```

La valeur du tag est obligatoire. Les options `--path`, `--title` et
`--content` sont invalides avec `--tag`.

### `show`

Affiche une note, un dossier ou un tag selon la cible sélectionnée.

```text
scn show [--note] [<id-or-path>] [filtres]
scn show --folder <id-or-path> [options]
scn show --tag <id-or-value> [options]
```

* `--note` est implicite lorsqu'aucune cible n'est fournie et que la commande
  peut être résolue sans ambiguïté.
* Les filtres ou options de recherche peuvent modifier ce qui est affiché.
* Si plusieurs types ou interprétations sont possibles sans cible explicite,
  la commande doit produire une erreur plutôt que deviner.
* Le format de sortie lisible est utilisé par défaut ; `--json` est prévu pour
  une sortie structurée.

La liste complète des filtres, la résolution des identifiants et le contenu
exact de la vue interactive sont **à définir**.

### `update`

```text
scn update --note <id> [options]
scn update --folder <id> [options]
scn update --tag <id> [options]
```

La commande est réservée à la modification d'un objet existant. Les champs
modifiables, les options correspondantes, la gestion des champs absents et le
comportement du formulaire sont **à définir**.

### `move`

```text
scn move --note <id> <destination>
```

Le déplacement d'une note est prévu, mais la commande et ses règles sont
**à définir** : déplacement vers un dossier ou un chemin, gestion des
conflits, déplacement des dossiers et éventuelles contraintes de cycle.

### `remove`

Supprime un objet existant.

```text
scn remove [--note] <id-or-path>
scn remove --folder <id-or-path>
scn remove --tag <id-or-value>
```

* `--note` est implicite lorsqu'aucune cible n'est fournie.
* Une confirmation est demandée avant la suppression.
* `--force` permet de supprimer sans confirmation.
* Les conséquences de la suppression d'un dossier non vide et d'un tag encore
  utilisé sont **à définir**.

## Recherche et navigation

### `finder`

`finder` ouvre une vue interactive de recherche et de navigation. Il ne s'agit
pas d'une commande de recherche limitée à un argument `query`.

```text
scn finder [options]
```

Le comportement de la vue, les raccourcis clavier, les filtres disponibles et
le mode de sortie non interactif sont **à définir**.

### `graph`

`graph` ouvre une vue d'exploration des relations entre les notes, les tags et
les dossiers.

```text
scn graph [options]
```

Le périmètre, le calcul des relations, les options de filtrage et le rendu
textuel ou interactif sont **à définir**.

## Conventions

* Les notes sont identifiées par un identifiant ou un chemin lorsque la
  commande l'autorise.
* Les dossiers sont identifiés par un identifiant ou un chemin.
* Les tags sont identifiés par un identifiant ou leur valeur.
* Les options de type (`--note`, `--folder`, `--tag`) sont mutuellement
  exclusives.
* Une option incompatible avec la cible sélectionnée produit une erreur
  explicite.
* Les sorties sont lisibles par défaut ; `--json` est disponible lorsque cela
  est pertinent.
* Les codes d'erreur et le format exact des messages sont **à définir**.

## Hors périmètre

Ce document ne définit pas :

* le modèle de données et le stockage ;
* la formule de calcul des relations ;
* les algorithmes de recherche ;
* les règles métier non précisées dans les sections précédentes ;
* l'architecture interne de l'application ;
* l'implémentation technique des formulaires et des vues interactives.
