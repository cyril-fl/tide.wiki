# Conception — Machine à états de la CLI

## Intention

La CLI peut être comprise comme deux niveaux distincts :

1. Le parseur transforme les arguments en intention utilisateur.
2. Un workflow exécute cette intention et gère les éventuelles étapes
   interactives.

La CLI ne doit donc pas être pensée uniquement comme une suite de commandes,
mais comme un système capable de suspendre une action, de demander une
information, puis de reprendre son exécution.

## Architecture générale

```text
Arguments CLI
    ↓
Parser
    ↓
Intent
    ↓
Workflow / machine à états
    ↓
Effects
    ├── ouvrir un formulaire
    ├── afficher une erreur
    ├── lire ou écrire dans le stockage
    └── afficher un résultat
```

Le parseur ne doit pas contenir les règles de transition. La machine à états
ne doit pas dessiner directement l'interface ni dépendre directement d'un
stockage concret.

## Intention utilisateur

Le parseur transforme une commande en structure indépendante de l'interface :

```go
type Action int

const (
	Add Action = iota
	Show
	Update
	Move
	Remove
)

type Target int

const (
	Note Target = iota
	Folder
	Tag
)

type Intent struct {
	Action  Action
	Target  Target
	Path    string
	Title   string
	Content string
	Tags    []string
}
```

Cette structure représente ce que l'utilisateur veut faire. Elle ne décrit
pas encore comment l'action sera exécutée.

## États et transitions

Un état représente l'étape courante d'un workflow. Un événement représente une
entrée reçue par la machine : argument CLI, réponse à un formulaire,
confirmation, résultat du stockage ou erreur.

```go
type State interface {
	Handle(Event) (State, Effect, error)
}

type Event struct {
	Kind  EventKind
	Value any
}

type Effect struct {
	Kind EventKind
	Data any
}
```

Une transition doit rester explicite :

```text
état courant + événement → nouvel état + effet
```

Les états terminaux sont notamment `Completed`, `Cancelled` et `Error`.

## Workflow d'ajout d'une note

```text
Idle
 └── AddNote → ResolveAddNote

ResolveAddNote
 ├── données complètes → CreateNote
 ├── données incomplètes → NoteForm
 └── données invalides → Error

NoteForm
 ├── submit valide → CreateNote
 ├── submit incomplet → NoteForm
 └── cancel → Cancelled

CreateNote
 ├── succès → Completed
 └── erreur → Error
```

Règles prévues :

* Si le titre et le contenu sont disponibles, la note peut être créée.
* Si des informations obligatoires manquent, un formulaire est ouvert.
* Une soumission incomplète reste dans l'état du formulaire.
* Une annulation termine le workflow sans modifier les données.
* L'écriture dans le stockage est un effet externe, pas une transition cachée.

Exemple de transition simplifiée :

```go
type AddNoteState struct {
	Note NoteDraft
}

func (s AddNoteState) Handle(event Event) (State, Effect, error) {
	switch event.Kind {
	case EventSubmit:
		if s.Note.Title == "" || s.Note.Content == "" {
			return NoteFormState{Draft: s.Note}, EffectOpenForm, nil
		}

		return CreateNoteState{Draft: s.Note}, EffectNone, nil

	case EventCancel:
		return CancelledState{}, EffectNone, nil

	default:
		return s, EffectNone, ErrInvalidEvent
	}
}
```

Cet exemple est volontairement incomplet : les champs obligatoires et le
comportement exact du formulaire restent à définir dans la spécification de
la CLI.

## Workflows à prévoir

Les workflows devraient être introduits selon leur complexité :

```text
AddWorkflow
ShowWorkflow
RemoveWorkflow
```

Puis, lorsque leur comportement sera défini :

```text
UpdateWorkflow   # à définir
MoveWorkflow     # à définir
FinderWorkflow   # à définir
GraphWorkflow    # à définir
```

Les commandes simples peuvent rester des pipelines directs tant qu'elles ne
nécessitent pas plusieurs interactions :

```text
parse → validate → confirm → delete → result
```

Une machine à états devient pertinente lorsqu'une commande doit attendre une
entrée utilisateur, afficher plusieurs vues, ou reprendre après une action
intermédiaire.

## Finder

`finder` est naturellement un workflow interactif :

```text
FinderIdle
 ├── query changed → Searching
 ├── navigation → Selecting
 └── quit → Completed

Searching
 ├── results received → Results
 └── error → Error

Results
 ├── select → Preview
 ├── query changed → Searching
 └── quit → Completed

Preview
 ├── edit → Editing
 ├── back → Results
 └── quit → Completed
```

Les vues, raccourcis clavier, filtres et actions d'édition restent **à
définir**.

## Effets externes

La machine décide quels effets sont nécessaires, mais leur exécution doit être
déléguée à des composants séparés :

```text
State machine
    ↓
EffectOpenForm
EffectConfirm
EffectCreateNote
EffectLoadResults
EffectDeleteNote
    ↓
Runtime CLI / UI / stockage
```

Cette séparation permet de tester les transitions sans terminal réel ni base
de données. Elle permet également de remplacer une interface interactive par
une autre interface plus tard.

## Principes de conception

* Les transitions doivent être explicites et testables.
* Les états ne doivent pas dépendre directement du terminal.
* Le stockage doit être appelé via des effets ou des ports abstraits.
* Les erreurs doivent être représentées comme des événements ou des états,
  pas comme des sorties écrites au milieu d'une transition.
* Les workflows simples ne doivent pas être artificiellement transformés en
  machines complexes.
* Chaque état doit avoir une sortie claire : transition, effet, annulation ou
  erreur.

## Questions encore ouvertes

* Quels champs sont obligatoires pour chaque type d'objet ?
* Un formulaire est-il ouvert dès qu'un champ manque, ou seulement lorsque la
  commande ne contient aucune donnée ?
* Comment le runtime attend-il les réponses du formulaire ?
* Les effets sont-ils exécutés immédiatement ou placés dans une file ?
* Comment persister et reprendre un workflow interrompu ?
* Quelle interface commune utiliser entre la CLI classique et la vue Bubble
  Tea ?
