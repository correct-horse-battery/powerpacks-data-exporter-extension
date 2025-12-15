# Power Packs Data Exporter

A browser extension to export your Power Packs collection data from https://powerpacks.gamestop.com/.

## Installation

### Chrome

1. Goto [chrome://extensions/](https://www.notion.so/Power-Packs-Extension-Installation-2beb28c4b267801c842dec02b79365f8?pvs=21).

2. Enable **Developer mode.**
   <img width="2132" height="412" alt="image" src="https://github.com/user-attachments/assets/e4ea8249-7047-4846-8c79-6d5d7f35f37f" />

3. Drag the .zip file onto the extensions window (download from https://github.com/correct-horse-battery/powerpacks-data-exporter-extension/releases).
   <img width="2130" height="1140" alt="image" src="https://github.com/user-attachments/assets/796aa475-5e3d-4736-b79a-361be903b464" />

4. The extension will likely be in the extensions menu.
   <img width="1444" height="362" alt="image" src="https://github.com/user-attachments/assets/cc3a5f3f-98e2-44ea-a777-d1ca51f71043" />

5. Navigate to https://powerpacks.gamestop.com/collection and ensure you’re signed in.

6. Open up the extension and click **Download Collection**.
   <img width="1994" height="728" alt="image" src="https://github.com/user-attachments/assets/dc1b7f3b-e663-4c2f-8df1-9cbaccfb9069" />
   Download will automatically start once the entire collection is fetched. Example download file: [powerpacks-collection-2025-12-03T06-49-11.txt](https://raw.githubusercontent.com/correct-horse-battery/powerpacks-data-exporter-extension/refs/heads/main/examples/powerpacks-collection-2025-12-03T06-49-11.txt)

## Features

- Export your ACTIVE and SOLD collectibles
- Downloads as a text file in JSON Lines format
- Supports Chrome and Firefox

## Development

### Prerequisites

- Node.js

### Scripts

```bash
npm run build          # Build for both browsers
npm run build:chrome   # Build for Chrome only
npm run build:firefox  # Build for Firefox only

npm run package        # Create zip files for both browsers
npm run package:chrome # Create Chrome zip
npm run package:firefox # Create Firefox zip

npm run bump           # Bump minor version
npm run clean          # Remove dist folder and zip files
```

### Loading for Development

**Chrome:**

1. Run `npm run build:chrome`
2. Go to `chrome://extensions`
3. Enable "Developer mode"
4. Click "Load unpacked" and select `dist/chrome`

**Firefox:**

1. Run `npm run build:firefox`
2. Go to `about:debugging#/runtime/this-firefox`
3. Click "Load Temporary Add-on"
4. Select any file in `dist/firefox`
