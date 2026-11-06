# Thème

## Couleurs

Les couleurs de l'app se règlent par clé, à un seul endroit : `notes-app/app/app.config.ts`.

```ts
colors: { primary: 'blue', secondary: 'slate', neutral: 'plain' },
```

- `primary` : boutons, liens, élément actif.
- `secondary` : couleur d'appoint.
- `neutral` : les gris, d'où Nuxt UI tire les fonds, les textes et les bordures, en clair comme en sombre.
- Il existe aussi `success`, `info`, `warning` et `error`.

Chaque clé prend une palette Tailwind (`blue`, `emerald`, `zinc`…) ou une palette déclarée dans le projet. Dans les composants, on écrit `color="primary"`, `text-primary`, `bg-muted`… jamais une couleur en dur : tout suit le thème.

### Ajouter une palette

Déclare ses 11 nuances dans le bloc `@theme static` de `notes-app/app/assets/css/main.css`, comme la palette `plain` (des gris chauds, proches de ceux de Notion) :

```css
@theme static {
  --color-plain-50: #f7f7f5;
  /* … 100 à 900 … */
  --color-plain-950: #0f0f0f;
}
```

puis mets son nom en face d'une clé dans `app.config.ts`.

## Polices

Le texte est en **Reddit Sans**, le code en **Geist Mono**, réglés dans `main.css` (`--font-sans`, `--font-mono`). Le module `@nuxt/fonts` les télécharge au premier build et l'app les sert elle-même : le rendu est le même sur macOS et Linux. Le premier build a donc besoin d'Internet.

## Arrondis

`--ui-radius` dans `main.css` (0.25rem).
