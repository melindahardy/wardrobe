# Closet

A small personal app for building outfits from icons of my clothes.

- **Closet:** add pieces by type, style, color and pattern
- **Outfit:** pick a layer, top or dress, bottom, shoes and accessories
- **Saved:** keep outfits, plus back up and restore everything

Data is saved in the browser on each device (localStorage). Use **Saved → Back up your closet** to move data between devices or browsers.

## Install on iPhone
Open the site in Safari → Share → **Add to Home Screen**.

## Updating
Replace `index.html` with the new version, then bump `CACHE` in `sw.js` (for example `closet-v2`). Your saved clothes and outfits stay, since they live in the browser, not in the files.
