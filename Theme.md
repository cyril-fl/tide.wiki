# Theme

## Choosing a theme

Each account chooses its theme and its mode in Settings > Appearance (since v0.19.0). Both are stored on the account (`theme` and `color_mode` in `PATCH /api/me`) and follow it from one device to another.

- **Themes**: Notes (default), Dracula, Catppuccin, Nord, Gruvbox, Everforest, Tokyo Night, Vue, chosen with a click on their thumbnail.
- **Mode**: system (default), light or dark. The button at the bottom of the sidebar and the palette change it too.

![Choosing the theme in the settings](images/app-reglages-dracula.png)

## Adding a theme

A theme is two palettes: an accent color (`primary`: buttons, links, active item) and a gray scale (`neutral`: backgrounds, texts, borders). The grays serve light mode around 50 and dark mode around 900.

1. Declare its two palettes of 11 shades (50 to 950) in a `@theme static` block of `notes-app/app/assets/css/main.css`, for example `--color-nord-500` and `--color-nord-gray-50`.
2. Add it to the list in `notes-app/app/utils/themes.ts`: `{ id: 'nord', primary: 'nord', neutral: 'nord-gray' }`.
3. Repeat its id in `domain.Themes` (`notes-go/app/shared/domain/users.go`): the API refuses themes it does not know, and a test checks that the two lists match.
4. Give it a name in the app's messages, `settings.themes` in French and in English.
5. Check it in light and in dark.

In components, write `color="primary"`, `text-muted`, `bg-elevated`... never a hard-coded color: everything follows the theme.

## Fonts

Text is in **Reddit Sans**, code in **Geist Mono**, set in `main.css` (`--font-sans`, `--font-mono`). The `@nuxt/fonts` module downloads them at the first build and the app serves them itself: the rendering is the same on macOS and Linux. The first build therefore needs Internet.

## Radius

`--ui-radius` in `main.css` (0.25rem).
