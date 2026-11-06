# Titres et tags

Le titre et les tags d'une note **viennent de son texte**. On ne les saisit jamais à part, ni dans l'app, ni dans la CLI, ni par l'API.

## Le titre

À chaque enregistrement, le titre est recalculé :

1. le **premier titre markdown** de la note, quel que soit son niveau (`#`, `##`, `###`…) ;
2. sinon, les **50 premiers caractères de la première ligne de texte** ;
3. sinon (une note faite seulement de code ou de `#tags`), la note est **sans titre**.

Ne comptent pas : les blocs de code, les lignes faites seulement de `#tags`, les séparateurs (`---`). La mise en forme est retirée : `# Les **bases** de [Go](https://go.dev)` donne « Les bases de Go », et `- [ ] acheter du pain` donne « acheter du pain ».

| Contenu | Titre |
|---|---|
| `# Courses` puis du texte | Courses |
| `intro` puis `## Plan` | Plan |
| `du pain` / `et du lait` | du pain |
| `#go #sql` puis `idée` | idée |
| un bloc de code seul | sans titre |

Le chemin d'une note (`/Projets/Idées`), qui sert à la viser dans la CLI, suit son titre : changer le premier titre change le chemin.

## Les tags

Les tags d'une note sont les `#mots` de son texte, hors code et liens. Écrire `#idée` crée le tag et le lie à la note, l'effacer l'en retire. Renommer ou supprimer un tag corrige le texte de toutes ses notes. Un tag sans plus aucune note disparaît.

Un tag contient des lettres, chiffres, `_` ou `-`, avec au moins une lettre : `#go-lang` est un tag, `#123` et `C#` n'en sont pas.

## Les liens

`[[Titre]]` dans le texte relie la note à la note de ce titre, majuscules ou non, hors code.

- Si plusieurs notes ont ce titre, le lien ne mène nulle part : écris son chemin, `[[/Projets/Idées]]`.
- Un lien écrit avant que sa note existe se rattache dès qu'elle est créée ou prend ce titre.
- Quand une note change de titre, les `[[liens]]` qui y mènent sont réécrits dans les autres notes : un lien ne casse pas.
- Sous chaque note, l'app liste ses **liens** et ses **rétroliens** (les notes qui la citent). Le graphe relie les notes liées en trait plein.

## Mettre à niveau une ancienne base

Ces deux règles sont arrivées après coup. Pour une base créée avant, une commande à lancer une seule fois (relancée, elle ne change plus rien) :

```sh
notes sync-tags     # v0.4.0 : aligne les tags liés et les #tags du texte
notes sync-titles   # v0.8.0 : écrit « # Titre » en tête des notes dont le titre n'est pas dans le texte
notes sync-links    # v0.9.0 : relie les notes d'après leurs [[liens]]
```

`sync-titles` ne perd aucun titre : une note qui s'appelait « Courses » sans que ce mot soit dans son texte reçoit `# Courses` en première ligne. Les notes sans titre prennent leurs premiers mots. Pense à `make backup` (dans `notes-go`) avant.
