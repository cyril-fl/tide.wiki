# Thème

## Choisir un thème

Chaque compte choisit son thème et son mode dans Réglages > Apparence (depuis la v0.19.0). Les deux sont rangés sur le compte (`theme` et `color_mode` dans `PATCH /api/me`) et suivent d'un appareil à l'autre.

- **Thèmes** : Notes (par défaut), Dracula, Catppuccin, Nord, Gruvbox, Everforest, Tokyo Night, Vue, choisis d'un clic sur leur miniature.
- **Mode** : système (par défaut), clair ou sombre. Le bouton en bas de la barre latérale et la palette le changent aussi.

![Le choix du thème dans les réglages](images/app-reglages-dracula.png)

## Ajouter un thème

Un thème, c'est deux palettes : une couleur d'accent (`primary` : boutons, liens, élément actif) et une échelle de gris (`neutral` : fonds, textes, bordures). Les gris servent le mode clair vers 50 et le mode sombre vers 900.

1. Déclarer ses deux palettes de 11 nuances (50 à 950) dans un bloc `@theme static` de `notes-app/app/assets/css/main.css`, par exemple `--color-nord-500` et `--color-nord-gray-50`.
2. L'ajouter à la liste de `notes-app/app/utils/themes.ts` : `{ id: 'nord', primary: 'nord', neutral: 'nord-gray' }`.
3. Répéter son id dans `domain.Themes` (`notes-go/app/shared/domain/users.go`) : l'API refuse les thèmes qu'elle ne connaît pas, et un test vérifie que les deux listes concordent.
4. Lui donner un nom dans les messages de l'app, `settings.themes` en français et en anglais.
5. Le vérifier en clair et en sombre.

Dans les composants, on écrit `color="primary"`, `text-muted`, `bg-elevated`… jamais une couleur en dur : tout suit le thème.

## Polices

Le texte est en **Reddit Sans**, le code en **Geist Mono**, réglés dans `main.css` (`--font-sans`, `--font-mono`). Le module `@nuxt/fonts` les télécharge au premier build et l'app les sert elle-même : le rendu est le même sur macOS et Linux. Le premier build a donc besoin d'Internet.

## Arrondis

`--ui-radius` dans `main.css` (0.25rem).
