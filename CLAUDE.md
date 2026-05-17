# g-foto-swiper

Chrome extension (Manifest V3) that enhances Google Photos with swipe/keyboard navigation.

## Stack

- React 19 + TypeScript (strict)
- Vite 6 + vite-plugin-web-extension
- Biome (lint + format — no ESLint, no Prettier)
- Node 22 LTS

## Entry points

| File | Purpose |
|------|---------|
| `src/popup/` | Browser action popup (React) |
| `src/content/index.tsx` | Content script injected into `photos.google.com` |

## Commands

```bash
npm run dev      # watch build
npm run build    # production build → dist/
npm run check    # biome lint + format + organize imports
npm run lint     # biome lint only
npm run format   # biome format only
```

## Architecture

See `docs/architecture.md`.

## Conventions

- No default React import needed (`jsx: react-jsx`)
- Path alias `@/` → `src/`
- Biome enforces formatting — run `npm run check` before commit
- Content script communicates with popup via `chrome.runtime.sendMessage`
