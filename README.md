# Spanwire brand

Shared by the app (`Spanwire/spanwire`, at `frontend/brand/`) and the landing page (`Spanwire/landing`, at `brand/`) as a git submodule.

- `theme.css`: colour tokens (light, and dark via `prefers-color-scheme`), radius, and the Tailwind v4 `@theme` mapping. Import it after `@import "tailwindcss";`.
- `workbench.css`: the app's look, Workbench (close to VS Code's Dark Modern and Light Modern). The app imports it after `theme.css`; the landing page doesn't.
- `Logo.tsx`: `Mark` and `Logo`. Needs `--signal` from `theme.css`.
- `assets/`: the mark (dark ink for light surfaces, light for dark surfaces) and the app icon. Next.js wants icons inside `app/`, so consumers keep copies; re-copy when the mark changes.
- `design-system.md`: the design system.

Fonts can't be shared as files (`next/font` runs in each app). Both apps load Geist 400/500/600 as `--font-sans-loaded` and Geist Mono 400/500/600 as `--font-mono-loaded` (`next/font/google`).

Change the brand here, then in each consumer: `git submodule update --remote <path> && git commit -am "Update brand"`.

Light and dark: the theme follows the system setting; a page may pin one by setting `data-theme="light"` or `data-theme="dark"` on `<html>`. Map Tailwind's `dark:` variant to the same rule in each consumer:

```css
@custom-variant dark {
  &:where([data-theme="dark"], [data-theme="dark"] *) {
    @slot;
  }
  @media (prefers-color-scheme: dark) {
    &:where(:root:not([data-theme="light"]), :root:not([data-theme="light"]) *) {
      @slot;
    }
  }
}
```
