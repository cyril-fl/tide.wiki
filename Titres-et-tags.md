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

Les tags d'une note sont les `#mots` de son texte, hors code et liens. Écrire `#idée` crée le tag et le lie à la note, l'effacer l'en retire. Renommer ou supprimer un tag corrige le texte de toutes ses notes. Un tag retiré du texte de sa dernière note disparaît, mais pas encore celui dont la dernière note est effacée de la corbeille ([#15](https://github.com/cyril-fl/notes/issues/15)).

Un tag contient des lettres, chiffres, `_` ou `-`, avec au moins une lettre : `#go-lang` est un tag, `#123` et `C#` n'en sont pas.

## Les liens

Écris `[[Titre]]` pour relier une note à la note de ce titre (majuscules ou non, hors code). Dans l'app, taper `[[` propose les notes.

Un lien a deux formes dans le texte :

| Forme | Quand | Effet |
|---|---|---|
| `[[Courses]]` | tant qu'aucune note, ou plusieurs, ne s'appellent « Courses » | **en attente** : affiché en gris pointillé, relié dès qu'une seule note porte ce titre |
| `[Courses](note:3f2a…)` | dès qu'une seule note s'appelle « Courses » | **relié par id** : suit cette note même si une autre prend son titre ; le texte entre crochets suit son titre |

- À l'enregistrement, un `[[Titre]]` qui désigne une seule note devient la forme par id. Choisir une note dans le menu `[[` donne directement cette forme.
- Pour départager deux notes du même titre, écris le chemin : `[[/Projets/Idées]]`.
- Sous chaque note, l'app liste ses **liens** et ses **rétroliens** (les notes qui la citent). Le graphe relie les notes liées en trait plein.
