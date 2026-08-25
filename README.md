# Material Icon Theme (Custom) — Zed

A personal fork of the [Material Icon Theme](https://github.com/zed-extensions/material-icon-theme)
extension for [Zed](https://zed.dev), with extra file-suffix icons for
NestJS/Clean Architecture projects.

## What is different from upstream

| Suffix | Icon | Colour |
| --- | --- | --- |
| `*.interface.ts` | TypeScript declaration glyph | green `#4caf50` |
| `*.exception.ts` | TypeScript declaration glyph | red `#f44336` |

Everything else matches the upstream theme.

## Install

Zed cannot install this from the extension registry, so install it as a dev extension:

1. Clone this repository.
2. In Zed, open the command palette and run `zed: extensions`.
3. Click **Install Dev Extension** and select the cloned directory.
4. Set the icon theme in `settings.json`:

```json
{
  "icon_theme": "Material Icon Theme (Custom)"
}
```

After editing any icon or the theme JSON, run `zed: reload extensions` to see the change.

## Adding your own suffix icon

1. Drop an SVG into `icons/`.
2. Register it in `icon_themes/material-icon-theme-custom.json`:

```json
"file_icons": {
  "my-icon": { "path": "./icons/my-icon.svg" }
},
"file_suffixes": {
  "service.ts": "my-icon"
}
```

Zed matches the longest suffix, so compound suffixes such as `interface.ts` or
`exception.filter.ts` work.

## Credits and licence

- Extension scaffolding: [zed-extensions/material-icon-theme](https://github.com/zed-extensions/material-icon-theme), Apache-2.0 (see `LICENSE`).
- Icons: [PKief/vscode-material-icon-theme](https://github.com/PKief/vscode-material-icon-theme), MIT (see `LICENSE-ICONS`).
