# kora_theme agent guide

`kora_theme` is the shared design system for Kora NUI resources: `theme.json` (single source of colours, shape and fonts), `theme.css`/`theme.js` (browser runtime), `fonts/` (bundled OFL fonts and `catalog.json`), `theme_loader.lua`/`config.lua`/`shared.lua` (shared Lua: loader, behaviour config, token exports), `client/main.lua` (`/theme` command and picker), `client/bridge.lua` (imported by consumers), `web/` (picker UI), `vite-plugin.mjs`, `.workspace/test/` (offline tests) and `.workspace/qa/` (kora_qa feature files).

## Documentation

User-facing documentation lives in `.workspace/docs/` (Markdown, published via the Kora Docusaurus site, kora_docs_next). Read `.workspace/docs/index.md` first (hub and documentation map). Layout: `installation.md` (install, manifest, consumer setup, dependencies), `how-to-use.md` (player walkthrough, palette/shape/font resolution, Lua examples), `commands.md` (`/theme`), `api/` (`index.md`, `exports.md` token exports, `bridge.md` KoraTheme bridge, `picker.md` player theme exports) and topic pages (`theme-json.md`, `fonts.md`, `configuration.md`, `events.md`, `integration.md`, `tokens.md`, `ui.md`, `vite-plugin.md`, `testing.md`, `troubleshooting.md`). Update the page that owns the topic.

When you add, change, or remove a feature, config option, command, export, event, item, permission, or database table/column, update the matching page in `.workspace/docs/` in the same change (feature and behaviour changes must update the matching docs in the same change). Keep docs accurate to the code; do not document behaviour that does not exist.

Docs rules: plain Markdown with `title`/`sidebar_position` front matter (no `id`/`slug`), relative links only between docs pages, assets inside `.workspace/docs/`, fenced code blocks with a language, and no raw `<`, `>`, `{`, `}` outside code (pages are parsed as MDX). The release version comes from `fxmanifest.lua`'s `version` field.

## Shared contribution standards

Read [CONTRIBUTING.md](.github/CONTRIBUTING.md) before editing. Humans and agents follow
the same Kora standards and self-contained local Lua checks. Preserve the domain
constraints above and in module guides; record policy conflicts explicitly.

Copyright © 2026 Kora Framework (new contribution guidance).

Release notes live in `.workspace/CHANGELOG.md`.
