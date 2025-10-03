# Build & Distribution

## Overview
BARRELSTORM builds are currently shared in two ways:

- **Public Demo:**  
  [Itch.io – Barrelstorm](https://weeangusmcdread.itch.io/barrelstorm)  
  → Playable by anyone, acts as the main public showcase.

- **Private Previews:**  
  Hosted on **Netlify** (URL not listed here).  
  → Used for internal testing and previewing new features.  
  → Shared manually with testers.

---

## Build Process (Current)
1. Develop locally in Phaser/JS.  
2. Export via standard web build (static assets: `index.html`, JS bundle, assets).  
3. Deploy flow:
   - **Netlify:** drag-and-drop folder or git-push → auto-deploy.  
   - **Itch.io:** zip the build folder, upload through itch.io dashboard or `butler` CLI.  

No custom pipeline yet → builds are lightweight and manual.

---

## Planned Improvements
- Automate builds & deploy via CI/CD:
  - **GitHub Actions** → auto-export + deploy to Netlify preview branch.  
  - **Itch.io Butler** → scripted uploads for public demo updates.  
- Add **version tags** in build output (e.g., `0.1.0-alpha`) to track which build a tester is running.  
- Include **changelog.md** with each release build.  

---

## Notes
- Netlify previews should **not** be publicly indexed.  
- Itch.io demo is the official "public face" of BARRELSTORM.  
- Large updates → announce in Discord / devlog.  
