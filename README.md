# g-foto-swiper

Chrome extension that enhances Google Photos with swipe/keyboard navigation.

## Requirements

- Node 22 LTS ([nvm](https://github.com/nvm-sh/nvm): `nvm use`)
- npm

## Setup

```bash
nvm use
npm install
```

## Development

```bash
npm run dev
```

Builds to `dist/` and watches for changes.

**Load in Chrome:**
1. Go to `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked** → select the `dist/` folder
4. Navigate to [photos.google.com](https://photos.google.com)

## Production build

```bash
npm run build
```

## Linting & formatting

```bash
npm run check    # lint + format + organize imports (auto-fix)
npm run lint     # lint only
npm run format   # format only
```

## Icons

Add PNG icons to `public/icons/`:

| File | Size |
|------|------|
| `public/icons/icon16.png` | 16×16 |
| `public/icons/icon48.png` | 48×48 |
| `public/icons/icon128.png` | 128×128 |

Then add to `manifest.json`:

```json
"icons": {
  "16": "public/icons/icon16.png",
  "48": "public/icons/icon48.png",
  "128": "public/icons/icon128.png"
}
```

## Project structure

```
src/
  popup/        # Browser action popup (React)
  content/      # Content script for photos.google.com
public/
  icons/        # Extension icons (add manually)
docs/           # Architecture docs
manifest.json   # Chrome Manifest V3
```
