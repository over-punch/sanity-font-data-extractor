# sanity-font-data-extractor

Inspect OpenType metadata, variable-font axes, and font metrics directly inside Sanity Studio — drag in one or more `.otf` / `.ttf` / `.woff` / `.woff2` files and read their internals without leaving the CMS.

[![npm](https://img.shields.io/npm/v/@overpunch/sanity-font-data-extractor.svg)](https://www.npmjs.com/package/@overpunch/sanity-font-data-extractor)
[![Sanity Studio v6–v7](https://img.shields.io/badge/Sanity%20Studio-v6%20%C2%B7%20v7-f03e2f)](#compatibility)
[![license](https://img.shields.io/npm/l/@overpunch/sanity-font-data-extractor.svg)](https://www.npmjs.com/package/@overpunch/sanity-font-data-extractor)

A client-side React component for Sanity Studio (v6.27 or later, including v7). Upload font files and the component parses them in the browser with [`fontkit`](https://github.com/foliojs/fontkit), then surfaces the family/style/version, glyph count, metrics (units-per-em, ascent, descent, line gap), and the full parsed font object — including variable-font `fvar` axes and the `name` table — in an expandable inspector. Upload two or more fonts to compare their metrics side by side.

> **Privacy:** font bytes never leave the browser. Files are read with `FileReader` and parsed client-side via `fontkit`; nothing is uploaded to Sanity or any server.

## How it works

<img src="https://raw.githubusercontent.com/over-punch/sanity-font-data-extractor/main/assets/extraction-pipeline.svg?v=1" alt="Extraction pipeline: a font file is dropped onto the GetFontData component, read into a Uint8Array via FileReader, parsed by fontkit.create(), and the resulting font object drives the summary cards, the ObjectInspector tree, copy-to-clipboard JSON, and (with 2+ fonts) the side-by-side compare view." width="100%">

## Install

```bash
npm install @overpunch/sanity-font-data-extractor
```

Your Studio already provides `sanity`, `react` and `react-dom`. Install `fontkit`, which parses the fonts:

```bash
npm install fontkit@^2
```

| Peer dependency | Supported range | Notes |
|---|---|---|
| `sanity` | `^6.27.0 \|\| ^7.0.0` | Studio v6.27 or later, and v7 |
| `react` | `^19.2.2` | |
| `react-dom` | `^19.2.2` | |
| `fontkit` | `^2` | **optional** peer (`peerDependenciesMeta`) — required at runtime to parse fonts |

`@devtools-ds/object-inspector` (the metadata tree view), `@overpunch/sanity-ui-compat` (see [Compatibility](#compatibility)), `@sanity/ui` and `@sanity/icons` ship as direct dependencies, so you do not install them yourself.

## Compatibility

This one build runs on Studio v6 and v7, which both ship `@sanity/ui` v4 and `@sanity/icons` v5.

`@sanity/ui` v4 moved `Tooltip`, `Menu`, `MenuButton`, `MenuItem`, `Code`, `Popover`, `Autocomplete`, `Toast` and `useToast` out of the package root into subpath entries, and `@sanity/icons` v5 removed every named `*Icon` export.

The trap: **both packages still *declare* the removed names in their `.d.ts`, typed `never`.** A named import therefore type-checks, compiles green, and only then fails at runtime as an undefined component. `tsc` cannot see the breakage, so a passing build proves nothing here.

This package therefore imports **no `@sanity/ui` or `@sanity/icons` symbol directly**. Every primitive (`Card`, `Stack`, `Grid`, `usePrefersDark`, …) and every icon (`UploadIcon`, `TrashIcon`, `CopyIcon`, …) routes through [`@overpunch/sanity-ui-compat`](https://www.npmjs.com/package/@overpunch/sanity-ui-compat) and its `/icons` subpath, which resolve whichever namespace is actually installed at runtime and degrade gracefully when a symbol is absent:

```jsx
// src/GetFontData.jsx — no direct @sanity/ui or @sanity/icons import anywhere
import { Stack, Card, Grid, Heading, Text, Button, Badge, Flex, Box, usePrefersDark } from '@overpunch/sanity-ui-compat'
import { TrashIcon, UploadIcon, CopyIcon, CheckmarkIcon, CloseIcon } from '@overpunch/sanity-ui-compat/icons'
```

`@sanity/ui` (`^4.0.5`) and `@sanity/icons` (`^5.2.1`) are regular dependencies on the majors Studio v6 and v7 ship, so they share the Studio's own copies.

> **Verification status.** Checked in running Studios on `sanity` 6.27.0 and 7.1.0: upload (click and drag & drop), the summary cards, the metadata inspector and Compare view work the same in both. Please open an issue if something looks off.

## Usage

The package's default export is the `GetFontData` component. Mount it anywhere in your Studio — most commonly as a custom [Structure tool](https://www.sanity.io/docs/structure-builder-reference) or a desk view:

```jsx
import GetFontData from '@overpunch/sanity-font-data-extractor'
import { useClient } from 'sanity'
import { SearchIcon } from '@sanity/icons/Search'

export function FontInspector() {
	const client = useClient({ apiVersion: '2024-01-01' })

	return (
		<GetFontData
			icon={SearchIcon}
			client={client}
			displayName="Font Inspector"
		/>
	)
}
```

Then add it to your Studio's structure, for example:

```js
// sanity.config.js (structure tool)
S.view
	.component(FontInspector)
	.title('Font Inspector')
```

### Props

| Prop | Type | Description |
|---|---|---|
| `icon` | `React.ComponentType` | Icon component rendered next to the heading (e.g. a `@sanity/icons` icon). |
| `client` | `SanityClient` | A Sanity client instance. Accepted for forward compatibility; the current upload-and-parse flow runs entirely in the browser and does not query the client. |
| `displayName` | `string` | Heading shown above the upload area. |

## Features

- **Upload or drag & drop** one or many `.otf` / `.ttf` / `.woff` / `.woff2` files.
- **Summary cards** — family name, style name, glyph count, version at a glance.
- **Full metadata inspector** — the entire parsed `fontkit` object in an expandable, dark/light-aware [`ObjectInspector`](https://github.com/SafeStuffer/devtools-ds) tree, including variable-font `fvar` axes/instances and the OpenType `name` table.
- **Side-by-side compare** — upload 2+ fonts and switch to Compare view for a metrics table (family, style, full name, version, glyph count, units-per-em, ascent, descent, line gap), with differing values highlighted.
- **Copy metadata** — copy the parsed font object as formatted JSON to the clipboard.

> _A live screenshot of the inspector running inside Sanity Studio is welcome — the component is an interactive upload UI and cannot be captured headlessly. Maintainers/users: a Studio screenshot or GIF would slot in above._

## Requirements

- A Sanity Studio v6.27 or later project, including v7 (see [Compatibility](#compatibility)).
- Node.js 22.12 or later.
- A browser environment (the component is client-side React; it is not a CLI or server utility).

## Regenerating the diagram

The pipeline diagram is generated from a committed Mermaid source — no manual editing of the image:

```bash
npm run capture   # scripts/extraction-pipeline.mmd -> assets/extraction-pipeline.svg
```

## License

MIT © Quinn Keaveney / Liiift Studio
