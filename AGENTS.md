# AGENTS.md

Guidance for AI coding agents working in this repository.

## Overview

Monorepo of Docusaurus 3.5 packages (`~3.5.0`) that provide the shared theme/preset for Ionic documentation sites. Not a docs site itself — no content lives here. There are no tests (`npm test` is a stub) and no root workspaces: each package under `packages/` has its own `package.json` and `package-lock.json`, so run `npm install` inside each package.

## Packages

- `packages/theme-classic` (`@ionic-docs/theme-classic`) — Docusaurus theme plugin: swizzled components in `src/theme`, SCSS in `src/styles`, client modules (modern-normalize, design-system reset/tokens, compiled `custom.css`).
- `packages/preset-classic` (`@ionic-docs/preset-classic`) — fork of Docusaurus's preset-classic that registers both `@docusaurus/theme-classic` and `@ionic-docs/theme-classic`, plus sass, ideal-image, and PostCSS cascade-layer plugins.
- `packages/theme-classic-wrapper` — legacy wrapper around Docusaurus 2.0.0-beta.17 theme-classic; stale, not part of the build.

## Commands

- Build both publishable packages and pack tarballs into `dist/` (from repo root): `npm run build:local`
- theme-classic: `npm run build` (tsc → sass `src/styles/custom.scss` → `lib/styles/custom.css`; copies non-TS assets from `src/theme` to `lib/theme`; prettier on `lib/**/*.js`)
- preset-classic: `npm run build` (`tsc --build` + copy untyped files), `npm run watch`, `npm run fmt` (prettier)

**`lib/` is committed** in both packages (consumers install from git/npm using `lib/`). After changing `src/`, rebuild and commit the updated `lib/`. Release commits bump versions in both packages (preset's dep on `@ionic-docs/theme-classic` must be kept in sync) and the lockfiles.

## Architecture

- **CSS cascade layers (preset-classic `src/index.ts`)**: an inline `scope-styles` PostCSS plugin wraps every stylesheet in a `@layer` chosen by its source path, with order `reset, ds, preset.base, preset.custom, plugin, local`. It throws `Unable to scope styles for <file>` if a stylesheet matches no layer. Styles listed in the site's `theme.customCss` are intentionally left unlayered so site authors can override everything. `postcss-import` and `@csstools/postcss-cascade-layers` then downlevel the layers. Adding a new style source (new package, new plugin) may require a new path match here.
- **Theme overrides (`theme-classic/src/theme`)**: swizzled Docusaurus components. Per `src/theme/README.md`: avoid swizzling unless necessary, prefer shallow swizzles via `@theme-original`; unsafe swizzles must be added to `.prettierignore`, have changes marked with comments for easier Docusaurus upgrades, and never have their own styles edited — put styling in the partials under `src/styles/components`.
- Depends on the private `@ionic-internal/design-system` package for reset and token CSS.
- Node >= 18, TypeScript ~5.2, Prettier config `@ionic/prettier-config`.
