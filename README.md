# Coil Arcade Snake

An arcade take on Snake for phones and desktops. Swipe anywhere to steer (arrow keys or WASD on a keyboard). The edges wrap around, so only your own tail can end the game. The snake speeds up a little with every food.

**Power-ups:** Shield (pass through your tail once), Slow motion (6 s), Double points (8 s) and Shrink (trims your tail). They appear after the 3rd food and then every 4 foods, and fade after 8 seconds.

**Extras:** best score saved per device, sound with mute, vibration on supported Android phones, light and dark themes, auto-pause when the app goes to the background.

## Installable app (PWA)

The game is a Progressive Web App: it can be installed to the home screen and plays offline.

- **Android / Chrome / Edge:** tap **Install on this device** on the start screen, or use the browser menu's *Install app*.
- **iPhone / iPad (Safari):** tap **Share**, then **Add to Home Screen**.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole game (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/` | App icon (SVG master plus PNG sizes, maskable and Apple touch icons) |
| `vercel.json` | Vercel headers so the service worker and manifest update promptly |

## Deploy on Vercel

It is a static site with no build step.

1. In Vercel, choose **Add New → Project** and import `jng2012/snake-game`.
2. Leave **Framework Preset** as *Other*, with no build command and the output directory as the project root.
3. Deploy. Every push to `main` redeploys automatically.

Or from a terminal: `npx vercel --prod`.

## Releasing updates

After changing `index.html` or the icons, bump `VERSION` in `sw.js` (for example `coil-v2`) so installed copies pick up the new files.

## Run locally

Service workers need a web server, so don't open the file directly:

```
npx serve .
```

Then open the address it prints.
