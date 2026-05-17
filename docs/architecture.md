# Architecture

## Extension structure

```
Popup (src/popup/)
  └── React UI shown when clicking the extension icon
      └── Can send messages to content script via chrome.runtime.sendMessage

Content Script (src/content/index.tsx)
  └── Injected into https://photos.google.com/*
      └── Reads/manipulates DOM
      └── Listens for messages from popup
```

## Communication pattern

```
Popup → Content Script:  chrome.tabs.sendMessage(tabId, { action: "..." })
Content Script → Popup:  chrome.runtime.sendMessage({ action: "..." })
```

## Build output (dist/)

`vite-plugin-web-extension` generates:

```
dist/
  manifest.json         # processed manifest
  popup/
    index.html
    main.js
  content/
    index.js
```

## Manifest V3 constraints

- No persistent background pages — use service workers if needed
- Content Security Policy is strict — no inline scripts/eval
- `activeTab` permission granted only on user gesture
