# Social Icons

Each icon has three files:

- `<name>.svg` — brand-colored version (teal `#00b39f`)
- `<name>-light.svg` — monochrome dark glyph (`#1f2328`) for light backgrounds
- `<name>-dark.svg` — monochrome light glyph (`#f0f6fc`) for dark backgrounds

## Usage in Markdown (theme-aware)

GitHub renders `<picture>` with `prefers-color-scheme` in READMEs:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/social-icons/github-dark.svg">
  <img alt="GitHub" src="assets/social-icons/github-light.svg" width="32">
</picture>
```

Note: paths are relative to the README that embeds them — use `../assets/...` from `profile/README.md`.
