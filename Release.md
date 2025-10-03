# Release Process

## Overview
BARRELSTORM releases are **Itch.io only** at the moment.  
→ https://weeangusmcdread.itch.io/barrelstorm  

Netlify is used for **private test previews**, not for public release.

---

## Current Workflow
1. Prepare a stable build (playable, no crash-on-start bugs).
2. Zip the build folder (`index.html`, JS bundle, assets).
3. Upload to Itch.io:
   - via dashboard (manual upload), or  
   - via `butler push` CLI for faster iteration.
4. Update project page with:
   - New screenshots/gifs if relevant.
   - Short changelog entry in the description or devlog.

---

## Versioning
- **Semantic-ish tags** (e.g., `0.1.0-alpha`, `0.1.1-patch`).  
- Public demo doesn’t need strict semver, but keep incrementing so testers know what build they have.  
- Future: keep a `CHANGELOG.md` and sync with Itch.io devlog.

---

## Communication
- **Itch.io** is the canonical public distribution platform.  
- **Devlog posts** highlight major changes or milestones.  
- For now, no cross-posts (Steam / Epic / GOG to be decided later).

---

## Future Plans
- Explore other platforms (Steam, Epic, GOG) **only if interest builds up**.  
- Consider demo vs. full release split (Itch for demo, Steam for full game).  
- Automate release with CI/CD (GitHub Actions + Butler).
---

## Release Checklist

- [ ] Confirm build runs locally without fatal bugs.  
- [ ] Update version tag (e.g., `0.1.2-alpha`).  
- [ ] Zip build folder (`index.html`, bundle, assets).  
- [ ] Push to Itch.io  
  - [ ] via dashboard upload **or**  
  - [ ] `butler push build/ weeangusmcdread/barrelstorm:html5`  
- [ ] Update Itch.io project page:  
  - [ ] Screenshots/GIFs if needed  
  - [ ] Short changelog / devlog note  
- [ ] (Optional) Post devlog entry if it’s a significant update.  


---

> **Rule of thumb:**  
> *If it’s for players → ship on Itch.*  
> *If it’s for testers → ship on Netlify.*
