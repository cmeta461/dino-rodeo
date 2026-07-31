# DINO RODEO — Mobile Design Doc (v2.1, PWA-first)

**Version:** 2.1 — supersedes v1; v2.1 adds the four things v2 left to judgment: a programmatic icon generator (§2.2.1), exact code anchors for the touch patch (§2.7), drop-in iOS overlays (§2.8.1), and the Phase-2 storage migration code (§3.1). An implementer should never have to invent anything.
**Date:** 2026-07-30
**Source:** `dino-rodeo-2d.html`, `dino-rodeo.html`
**Chosen path:** PWA now → Capacitor store wrapper later

---

## 0. What changed from v1, and why

v1 designed a React Native app with a native 3D rewrite. That was wrong. It rested on an unmeasured assumption ("Three.js will be too slow in a WebView") and rebuilt several things the codebase already has.

Applying the ladder properly:

| Rung | Question | Answer |
|---|---|---|
| 1 | Does this need to be built at all? | **Mostly no.** Both games already run at 60fps in a mobile browser with working touch input. |
| 2 | Does it already exist here? | **Yes** — shared save file, mode switching, themed menus, HUD, pause. All already written. |
| 4 | Does a native platform feature cover it? | **Yes** — installable PWA gives home-screen icon, fullscreen, offline, no browser chrome. |
| 7 | Minimum code that works | ~4 small files + 3 patches. No build pipeline, no native toolchain. |

**What's genuinely missing** and must be built:

1. The games load three.js, GLTFLoader, and Google Fonts **from the network** — so they do not work offline today. This is the single largest task.
2. No manifest / service worker / icons.
3. Touch controls are sluggish (60px swipe to duck, no hold-to-duck).

Everything else is already done.

**Verified facts this design relies on** (checked against the actual files):

- Both files already read/write the same four `localStorage` keys → **the save file is already shared.** No sync layer needed.
- Both files already cross-link via `location.href` → **mode switching already works.** No router needed.
- Both files already contain themed menu / settings / game-over / prize screens → **no UI rebuild needed.**
- Network dependencies to remove: Google Fonts (both files), `cdnjs.cloudflare.com/.../three.min.js` and `cdn.jsdelivr.net/.../GLTFLoader.js` (3D only).

---

## 1. Target architecture

```
dino-game/                  ← this becomes the deployable PWA root
├── index.html              redirect → dino-rodeo-2d.html
├── dino-rodeo-2d.html      [existing, 3 small patches]
├── dino-rodeo.html         [existing, 3 small patches]
├── manifest.webmanifest    [new]
├── sw.js                   [new — service worker]
├── icons/
│   ├── icon-192.png        [new]
│   ├── icon-512.png        [new]
│   ├── icon-maskable-512.png
│   └── apple-touch-icon.png (180×180)
└── vendor/                 [new — was CDN]
    ├── three.min.js
    ├── GLTFLoader.js
    ├── fonts.css
    └── fonts/
        ├── rye-latin-400-normal.woff2
        └── special-elite-latin-400-normal.woff2
```

No bundler. No transpiler. No `package.json` in the shipped output. The PWA is static files.

---

## 2. Phase 1 — PWA

### 2.1 Vendor the CDN assets *(largest task; do this first)*

Fetch via npm, not by downloading URLs. **These exact paths are verified to exist** in the published packages:

```bash
# Run in a scratch directory, NOT in dino-game/
mkdir -p /tmp/vendor-pull && cd /tmp/vendor-pull
npm init -y
npm install three@0.128.0 @fontsource/rye @fontsource/special-elite

# Copy out the four files we need
DEST=/path/to/dino-game/vendor
mkdir -p "$DEST/fonts"

cp node_modules/three/build/three.min.js                        "$DEST/three.min.js"
cp node_modules/three/examples/js/loaders/GLTFLoader.js         "$DEST/GLTFLoader.js"
cp node_modules/@fontsource/rye/files/rye-latin-400-normal.woff2 "$DEST/fonts/"
cp node_modules/@fontsource/special-elite/files/special-elite-latin-400-normal.woff2 "$DEST/fonts/"
```

> **Pin three at 0.128.0.** The game targets r128 API (`outputEncoding`, `sRGBEncoding`). Do **not** upgrade — a newer three renames these and the scene breaks. Version pinning here is the lazy choice; migrating the API is not.

Create `vendor/fonts.css`:

```css
@font-face {
  font-family: 'Rye';
  font-style: normal;
  font-weight: 400;
  font-display: swap;
  src: url('./fonts/rye-latin-400-normal.woff2') format('woff2');
}
@font-face {
  font-family: 'Special Elite';
  font-style: normal;
  font-weight: 400;
  font-display: swap;
  src: url('./fonts/special-elite-latin-400-normal.woff2') format('woff2');
}
```

**Patch both HTML files** — replace the Google Fonts `<link>` (line 7 in each):

```diff
- <link href="https://fonts.googleapis.com/css2?family=Rye&family=Special+Elite&display=swap" rel="stylesheet">
+ <link href="vendor/fonts.css" rel="stylesheet">
```

**Patch `dino-rodeo.html` only** — replace the two script tags (lines ~166–167):

```diff
- <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
- <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js"></script>
+ <script src="vendor/three.min.js"></script>
+ <script src="vendor/GLTFLoader.js"></script>
```

**Acceptance:** open DevTools → Network, hard-reload each game, and confirm **zero** requests to any external domain.

### 2.2 Icons

Source art: the T-Rex sprite or a "DINO RODEO" wordmark on `#e8d5a3` (rodeo paper). Needed sizes:

| File | Size | Notes |
|---|---|---|
| `icons/icon-192.png` | 192×192 | |
| `icons/icon-512.png` | 512×512 | |
| `icons/icon-maskable-512.png` | 512×512 | Art inside centre **80%** — Android crops to a circle |
| `icons/apple-touch-icon.png` | 180×180 | No transparency; iOS renders alpha as black |

Generate from one 1024×1024 master:

```bash
# ImageMagick
convert master.png -resize 192x192 icons/icon-192.png
convert master.png -resize 512x512 icons/icon-512.png
convert master.png -resize 180x180 -background '#e8d5a3' -alpha remove -alpha off icons/apple-touch-icon.png
```

### 2.2.1 No artist? Generate all four icons programmatically

If nobody is drawing a master, do not improvise one — save this as `icon-generator.html` anywhere, open it in a browser, click the four buttons, drop the downloads into `icons/`. It draws the game's own pixel T-Rex on rodeo paper. Delete the file afterwards; it does not ship.

```html
<!DOCTYPE html><meta charset="utf-8"><title>icon gen</title>
<body style="background:#333;text-align:center;font-family:sans-serif">
<canvas id="c" width="1024" height="1024" style="width:256px;border:1px solid #999"></canvas><br>
<button onclick="dl(192,'icon-192.png')">192</button>
<button onclick="dl(512,'icon-512.png')">512</button>
<button onclick="dl(512,'icon-maskable-512.png',true)">maskable 512</button>
<button onclick="dl(180,'apple-touch-icon.png')">apple 180</button>
<script>
const TREX = [ // same map as SPRITES.trex in dino-rodeo-2d.html — keep in sync if it changes
"..........XXXXX","..........XoXXX","..........XXXXX","..........XXX..","..........XXXXd",
"X.........XXX..","X........XXXX..","XX......XXXXd..","XXX....XXXXX...","XXXXXXXXXXXX...",
".XXXXXXXXXXX...","..XXXXXXXXX....","...XXXXXXX.....","....XXXXX......"];
const COL = {X:"#7da87b", d:"#5a7a58", o:"#1a1a1a"};
function draw(ctx, S, maskable){
  const pad = maskable ? S*.1 : 0, A = S - pad*2;         // maskable: art in centre 80%
  ctx.fillStyle = "#e8d5a3"; ctx.fillRect(0,0,S,S);        // paper — full bleed, incl. apple
  ctx.strokeStyle = "#3b2412"; ctx.lineWidth = S*.02;
  ctx.strokeRect(pad+S*.03, pad+S*.03, A-S*.06, A-S*.06);  // poster border
  const ps = A*.045, ox = pad+(A-15*ps)/2, oy = pad+A*.16; // 15 = map width
  for (let r=0;r<TREX.length;r++) for (let c=0;c<TREX[r].length;c++){
    const ch = TREX[r][c]; if (ch===".") continue;
    ctx.fillStyle = COL[ch]; ctx.fillRect(ox+c*ps, oy+r*ps, ps+.5, ps+.5);
  }
  ctx.fillStyle = "#8f2f1e"; ctx.textAlign = "center";
  ctx.font = `bold ${A*.11}px Georgia, serif`;             // system font — no vendored-font dependency
  ctx.fillText("DINO", S/2, pad+A*.85);
  ctx.fillText("RODEO", S/2, pad+A*.96);
}
draw(document.getElementById("c").getContext("2d"), 1024, false);
function dl(size, name, maskable){
  const cv = document.createElement("canvas"); cv.width = cv.height = size;
  draw(cv.getContext("2d"), size, !!maskable);
  const a = document.createElement("a"); a.download = name; a.href = cv.toDataURL("image/png"); a.click();
}
</script>
```

Every output has the opaque paper background, so the apple icon needs no special flattening.

### 2.3 `manifest.webmanifest`

```json
{
  "name": "Dino Rodeo",
  "short_name": "Dino Rodeo",
  "description": "Outrun the trail. Jump the cactus.",
  "start_url": "./dino-rodeo-2d.html",
  "scope": "./",
  "display": "fullscreen",
  "display_override": ["fullscreen", "standalone"],
  "orientation": "landscape",
  "background_color": "#e8d5a3",
  "theme_color": "#8f2f1e",
  "categories": ["games"],
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "icons/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

`start_url` points at the 2D game because it's the reliable-60fps mode; the player can switch to 3D from its menu.

### 2.4 `sw.js` — service worker

Cache-first over a fixed precache list. The game has no server and no dynamic data, so this is the simplest correct strategy.

```js
// Bump CACHE on every asset change, or users keep the old files forever.
const CACHE = 'dino-rodeo-v1';

const ASSETS = [
  './',
  './index.html',
  './dino-rodeo-2d.html',
  './dino-rodeo.html',
  './manifest.webmanifest',
  './vendor/three.min.js',
  './vendor/GLTFLoader.js',
  './vendor/fonts.css',
  './vendor/fonts/rye-latin-400-normal.woff2',
  './vendor/fonts/special-elite-latin-400-normal.woff2',
  './icons/icon-192.png',
  './icons/icon-512.png',
  './icons/icon-maskable-512.png',
  './icons/apple-touch-icon.png',
];

self.addEventListener('install', e => {
  e.waitUntil(
    caches.open(CACHE)
      .then(c => c.addAll(ASSETS))
      .then(() => self.skipWaiting())
  );
});

self.addEventListener('activate', e => {
  e.waitUntil(
    caches.keys()
      .then(keys => Promise.all(keys.filter(k => k !== CACHE).map(k => caches.delete(k))))
      .then(() => self.clients.claim())
  );
});

self.addEventListener('fetch', e => {
  if (e.request.method !== 'GET') return;
  e.respondWith(
    caches.match(e.request).then(hit => hit || fetch(e.request).catch(() => caches.match('./dino-rodeo-2d.html')))
  );
});
```

> **`addAll` is atomic** — if any one path 404s, the whole install fails silently and the app won't work offline. Verify every path in `ASSETS` exists before shipping. This is the most common PWA bug.

### 2.5 HTML head patches

Add to `<head>` of **both** files, after the existing `<meta name="viewport">`:

```html
<link rel="manifest" href="manifest.webmanifest">
<meta name="theme-color" content="#8f2f1e">

<!-- iOS: no manifest support for these; needs the legacy meta tags -->
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Dino Rodeo">
<link rel="apple-touch-icon" href="icons/apple-touch-icon.png">
```

Also widen the viewport tag to cover notches and block zoom:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
```

Register the worker — add before `</body>` in **both** files:

```html
<script>
if ('serviceWorker' in navigator) {
  addEventListener('load', () => navigator.serviceWorker.register('sw.js').catch(()=>{}));
}
</script>
```

`index.html` (new, one line of content):

```html
<!DOCTYPE html>
<meta charset="utf-8">
<title>Dino Rodeo</title>
<meta http-equiv="refresh" content="0; url=dino-rodeo-2d.html">
<a href="dino-rodeo-2d.html">Play Dino Rodeo</a>
```

### 2.6 CSS — stop the browser fighting the game

Add to the `html,body` rule in **both** files:

```css
html,body{
  /* existing rules stay */
  touch-action:none;              /* kill double-tap zoom + pan */
  overscroll-behavior:none;       /* kill pull-to-refresh */
  -webkit-user-select:none; user-select:none;
  -webkit-tap-highlight-color:transparent;
  -webkit-touch-callout:none;     /* no long-press menu */
}
```

And inset the HUD for notches (both files):

```css
#hud{
  /* existing rules stay */
  padding-top:    max(14px, env(safe-area-inset-top));
  padding-left:   max(20px, env(safe-area-inset-left));
  padding-right:  max(20px, env(safe-area-inset-right));
}
```

`env(safe-area-inset-*)` works because of `viewport-fit=cover` in §2.5.

### 2.7 Touch controls rewrite

Replace the existing `touchstart`/`touchmove` handlers in **both** files with the block below. Same code works in both — they share the `jump()` / `duck()` API.

**Exact code to delete** (identical in both files — search for `touchY0`; delete the `let touchY0` declaration line plus both listeners, 7 lines total):

```js
let touchY0 = 0;
addEventListener("touchstart", e => {
  if (e.target.closest(".overlay,.hudbox")) return;
  touchY0 = e.touches[0].clientY; jump();
}, {passive:true});
addEventListener("touchmove", e => {
  if (e.touches[0].clientY - touchY0 > 60){ duck(true); setTimeout(()=>duck(false), 600); }
}, {passive:true});
```

Do not anchor on line numbers — they drift. Anchor on the code above; it must match exactly once per file, immediately before the `FLOW` section banner comment.

```js
// ---- touch: tap = jump, hold lower third = duck, swipe down = quick duck ----
(() => {
  let duckHeld = false, startY = 0, startT = 0, swiped = false;
  const isUI = t => t.closest && t.closest(".overlay,.hudbox");

  addEventListener("touchstart", e => {
    if (isUI(e.target)) return;
    e.preventDefault();                       // no synthetic click/zoom
    const t = e.touches[0];
    startY = t.clientY; startT = Date.now(); swiped = false;

    if (t.clientY > innerHeight * (2/3)) {    // lower third = hold to duck
      duckHeld = true; duck(true);
    } else {
      jump();                                 // fires immediately, same frame
    }
  }, {passive:false});

  addEventListener("touchmove", e => {
    if (duckHeld || swiped || isUI(e.target)) return;
    const dy = e.touches[0].clientY - startY;
    if (dy > 40 && Date.now() - startT < 300) {
      swiped = true; duck(true); setTimeout(() => duck(false), 600);
    }
  }, {passive:true});

  const release = () => { if (duckHeld) { duckHeld = false; duck(false); } };
  addEventListener("touchend", release,    {passive:true});
  addEventListener("touchcancel", release, {passive:true});
})();
```

Key points: jump fires on `touchstart` (never `touchend` — latency is the whole game), swipe threshold drops 60px→40px with a 300ms cap so a slow drag doesn't trigger it, and hold-to-duck releases properly on `touchcancel` (which fires when a notification slides in).

### 2.8 iOS caveats — read before testing

| Issue | Effect | Handling |
|---|---|---|
| No install prompt | Users must tap Share → *Add to Home Screen* | Show a one-time hint on iOS Safari. Detect: `navigator.standalone === false` and iOS UA |
| `orientation` in manifest ignored | iOS won't force landscape | Accept it, or show a "rotate your device" overlay when `innerHeight > innerWidth` |
| AudioContext starts suspended | Music silent until a user gesture | Already handled — `Music.ensure()` calls `resume()` and runs on the start tap. **Verify on device.** |
| Silent switch mutes WebAudio | Music dead with the ringer off, no error | Known iOS behaviour. Document it; a native wrapper (Phase 2) can override |
| Cache eviction | PWA data can be purged after ~7 days unused | `localStorage` scores may vanish. Acceptable for v1; Phase 2 fixes it |
| `100vh` includes browser chrome | Layout shifts | Game uses `innerHeight` in JS and `inset:0`, so unaffected |

Android/Chrome has none of these — it gets a real install prompt, honours `orientation`, and persists storage.

### 2.8.1 Drop-in code for the two iOS overlays

Both snippets are self-contained (inline styles, no CSS edits). Add once, before `</body>`, in **both** files — after the service-worker registration from §2.5.

**Install hint** (iOS Safari only, browser tab only, shown once ever):

```html
<script>
(() => {
  const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent);
  const inBrowser = !navigator.standalone && !matchMedia('(display-mode: fullscreen)').matches
                                          && !matchMedia('(display-mode: standalone)').matches;
  if (!isIOS || !inBrowser || localStorage.getItem('dinoRodeoIosHint')) return;
  const d = document.createElement('div');
  d.style.cssText = 'position:fixed;left:8px;right:8px;bottom:8px;z-index:99;background:#e8d5a3;' +
    'color:#3b2412;border:3px solid #3b2412;padding:10px 14px;font-family:monospace;font-size:13px;text-align:center';
  d.innerHTML = 'Add me to yer home screen, partner: tap <b>Share</b> &#x2192; <b>Add to Home Screen</b> ' +
    '<button style="margin-left:8px;border:2px solid #3b2412;background:none;font:inherit">GOT IT</button>';
  d.querySelector('button').onclick = () => { localStorage.setItem('dinoRodeoIosHint','1'); d.remove(); };
  document.body.appendChild(d);
})();
</script>
```

**Rotate-to-landscape overlay** (all platforms; covers iOS ignoring the manifest's `orientation`):

```html
<script>
(() => {
  const d = document.createElement('div');
  d.style.cssText = 'position:fixed;inset:0;z-index:100;display:none;background:#1a0f08;color:#e8d5a3;' +
    'align-items:center;justify-content:center;text-align:center;font-family:monospace;font-size:20px';
  d.innerHTML = '&#x1F504;<br>turn yer phone sideways, partner';
  document.body.appendChild(d);
  const check = () => { d.style.display = innerHeight > innerWidth ? 'flex' : 'none'; };
  addEventListener('resize', check); check();
})();
</script>
```

The game keeps running behind the rotate overlay; that is fine — it blocks input (it is on top) and the player rotates within a second. Pausing on rotate is extra state for no real gain.

### 2.9 Deploy

Any static host with **HTTPS** (mandatory — service workers refuse to register otherwise). GitHub Pages, Netlify, Cloudflare Pages, Vercel — all free and all work by dropping the folder in.

```bash
# Local test (service workers also allow http://localhost)
cd dino-game && python3 -m http.server 8080
```

Test on a real phone over your LAN via HTTPS, or use the host's preview URL. `http://192.168.x.x` will **not** register a service worker.

### 2.10 Phase 1 verification checklist

- [ ] DevTools → Network shows zero external-domain requests on both games
- [ ] DevTools → Application → Manifest: no errors, icons all resolve
- [ ] DevTools → Application → Service Workers: activated and running
- [ ] Load once online, enable **airplane mode**, hard-reload → both games fully playable
- [ ] Android Chrome shows the install prompt; installs with correct icon and name
- [ ] iOS Safari → Add to Home Screen → launches fullscreen with no Safari chrome
- [ ] Tap jumps with no perceptible delay; hold on lower third ducks continuously
- [ ] No pull-to-refresh, no double-tap zoom, no text selection, no long-press menu
- [ ] HUD clear of the notch in both landscape orientations
- [ ] Set a score in 2D, switch to 3D via the menu → same best score shows
- [ ] Bump `CACHE` in `sw.js`, redeploy, reload twice → new version appears

**Estimated effort:** one focused afternoon, most of it on §2.1 and icon art.

---

## 3. Phase 2 — Capacitor wrapper *(only when you want store listings)*

Trigger: you want an App Store / Play Store presence, or you need to fix the iOS caveats in §2.8.

Nothing from Phase 1 is thrown away. Capacitor wraps the same static folder.

```bash
npm init -y
npm install @capacitor/core @capacitor/cli
npx cap init "Dino Rodeo" com.yourname.dinorodeo --web-dir=dino-game
npm install @capacitor/ios @capacitor/android
npx cap add ios && npx cap add android
npx cap sync
```

`capacitor.config.json`:

```json
{
  "appId": "com.yourname.dinorodeo",
  "appName": "Dino Rodeo",
  "webDir": "dino-game",
  "plugins": {
    "SplashScreen": { "launchShowDuration": 800, "backgroundColor": "#e8d5a3" }
  }
}
```

**Only** add native plugins for things the web genuinely cannot do:

| Need | Plugin | Why native |
|---|---|---|
| Lock landscape on iOS | `@capacitor/screen-orientation` | iOS ignores the manifest |
| Real haptics on iOS | `@capacitor/haptics` | `navigator.vibrate` is Android-only |
| Durable save | `@capacitor/preferences` | Survives the storage eviction in §2.8 |
| Hide status bar | `@capacitor/status-bar` | |
| Audio with the silent switch on | native audio session config | iOS-only annoyance |

Integration stays trivial because the web code keeps working — guard each call:

```js
const Native = window.Capacitor?.Plugins;
const haptic = () => Native?.Haptics
  ? Native.Haptics.impact({style:'LIGHT'})
  : navigator.vibrate?.(10);
```

### 3.1 Storage migration to `Preferences` — the actual code

On the web, `localStorage` keeps working untouched. Under Capacitor, mirror it into `Preferences` so saves survive WebView storage eviction. Add this **as the first `<script>` in `<head>`** of both files (Capacitor injects its runtime before any page script, so the plugin is available):

```html
<script>
(() => {
  const P = window.Capacitor?.Plugins?.Preferences;
  if (!P) return;                                   // plain web — nothing to do
  const KEYS = ['dinoRodeoBest','dinoRodeoCkpt','dinoRodeoGold','dinoRodeoTheme','dinoRodeoIosHint'];
  // persist: mirror every write into Preferences (games only ever use setItem)
  const orig = localStorage.setItem.bind(localStorage);
  localStorage.setItem = (k, v) => { orig(k, v); if (KEYS.includes(k)) P.set({ key: k, value: String(v) }); };
  // restore: Preferences is the durable truth. get() is async and the game reads
  // localStorage synchronously at load — so restore, and reload once if anything differed.
  Promise.all(KEYS.map(k => P.get({ key: k }).then(({value}) => {
    if (value !== null && localStorage.getItem(k) !== value){ orig(k, value); return true; }
    return false;
  }))).then(changed => {
    if (changed.some(Boolean) && !sessionStorage.getItem('dinoPrefsReloaded')){
      sessionStorage.setItem('dinoPrefsReloaded', '1');   // guard: at most one reload per launch
      location.reload();
    }
  });
})();
</script>
```

The reload only ever fires on the first launch after an eviction (or first install with an old save) — every normal launch finds `localStorage` already matching and does nothing. No game code changes: the games keep calling `localStorage` and the shim makes it durable.

Store checklist: icons/splash per store specs, screenshots (landscape, both modes, 4–6 each), content rating questionnaire (expect 4+/Everyone), privacy forms — **declare no data collected**, which is true and is the easiest possible review. Apple Developer is $99/yr; Google Play is $25 once and now requires a closed test before production for new accounts, so start that early.

---

## 4. Contingency — native 3D rewrite *(measurement-triggered; probably never)*

**Do not start this without data.** v1 of this doc assumed the 3D game would be too slow in a WebView and designed a month of work on that assumption. Test it instead:

1. Complete Phase 1 (three.js is now local, so this is testable offline).
2. Install the PWA on the cheapest Android device you care about supporting.
3. Play **level 5** (most obstacles, night lighting) with the HUD visible.
4. Measure: Chrome DevTools remote debugging → Performance, or add a frame counter to the HUD.

**Decision:**

| Result | Action |
|---|---|
| ≥30fps | Ship it. This section is dead. |
| 20–30fps | Apply the perf budget below — one day of work. Re-measure. |
| <20fps after the budget | Consider gating 3D behind a device check and defaulting weak devices to the 2D game. |
| Still unacceptable, and 3D is essential | *Then* evaluate a native rewrite. |

**Perf budget** (applies to the WebView exactly as it would to native GL — try this before any rewrite):

| Setting | Current | Change to | Why |
|---|---|---|---|
| `antialias` | `true` | `false` | Biggest single win |
| `setPixelRatio` | `min(dpr,2)` | `1` | Fragment cost scales with the square |
| `shadowMap.enabled` | `true`, 2048², PCFSoft | `false` | The #1 cost in this scene |
| Player shadow | real | flat dark ellipse mesh | Near-free, reads the same |
| Mesas / bg cacti / clouds / stars | 14 / 8 / 6 / 600 | 8 / 5 / 4 / 300 | |
| `camera.far` | 300 | 140 | Fog already hides the boundary |
| `toneMapping` | ACESFilmic | `NoToneMapping` | Measurable fragment cost |

Realistic expectation: these cuts alone typically double the frame rate on weak GPUs. A rewrite costs ~4 weeks; this costs a day.

---

## 5. Constants reference

> **Do not modify.** These are the output of collision-fairness analysis (see Appendix A). Changing any value can silently reintroduce impossible obstacles. Both files carry `console.assert` self-checks that will fail loudly in DevTools if you break an invariant.

### Levels (shared by both games; total distance 3100)

| # | Name | dist | speed | spawn | Obstacles |
|---|---|---|---|---|---|
| 1 | DUSTY TRAIL | 400 | 16 | 1.9 | cactus |
| 2 | TUMBLEWEED ALLEY | 500 | 19 | 1.6 | + tumbleweed |
| 3 | VULTURE CANYON | 600 | 22 | 1.4 | + vulture |
| 4 | RATTLER RIDGE | 700 | 25 | 1.2 | + snake |
| 5 | OUTLAW SUNSET | 900 | 29 | 1.0 | + tnt |

Difficulty: GREENHORN `spd .80 / spawn 1.30` · RANCH HAND `1.00 / 1.00` · GUNSLINGER `1.15 / .85` · OUTLAW `1.30 / .70`
Speed ramp `+0.12/s²`. Score `= floor(dist)`. Night levels: index ≥ 3.

### 2D (pixel units)

`PX 13` · `G -2400` · `JUMP_V 780` (apex 126.75px) · `PLAYER_X 130` · `HIT_W 34` · `HIT_H 56` / `26` ducking · `GROUND = round(H*0.78)`
Cactus fairness: `SAFE 0.75` · `PW 31` · width `n*22+6` · `H 45–78` · floor `30` · eps `6` · speed clamp `120`

### 3D (world units)

`G -60` · `JUMP_V 21` (apex 3.675) · `PLAYER_X 0` · `PLAYER_W 0.9` · `PLAYER_H 2.0` / `1.0` ducking · `COLLIDE_EPS 0.15`
Cactus fairness: `SP 0.75` · `SAFE 0.65` · width `(n-1)*0.75+0.8` · `H 1.6–2.8` · floor `1.2` · speed clamp `9`

### Storage keys (already shared between both games)

| Key | Type | Meaning |
|---|---|---|
| `dinoRodeoBest` | int as string | best score (= max distance reached) |
| `dinoRodeoCkpt` | `0`–`4` as string | highest level index reached; menus offer resume when > 0 |
| `dinoRodeoGold` | `"1"` or absent | golden-jackalope avatar unlocked (finish level 5) |
| `dinoRodeoTheme` | `"rodeo"` or `"chrome"` | visual theme; `"chrome"` is the classic B&W look |
| `dinoRodeoIosHint` | `"1"` or absent | iOS install hint dismissed (added in §2.8.1) |

### The two invariants

```
airtime_above(h) = sqrt(JUMP_V² − 2·|G|·h) / (|G|/2)
overlap_time     = (cluster_width + player_width) / scroll_speed

A:  overlap_time ≤ airtime_above(h − eps)   for every emittable cluster
B:  obstacle geometry is centred on the mesh origin, because the
    hitbox is centred there                 (3D only)
```

---

## Appendix A — why those constants exist

**2D bug:** a 3-cactus cluster could be 72px wide and 78px tall. The jump holds the player above 78px for ~0.427s, but at default level-1 speed the cluster overlapped the player for ~0.495s. No timing cleared it — impossible, not merely hard. Fix: cap cluster width/height by current scroll speed, thinning the cluster when even the shortest cactus won't fit. Worst-case margin now 1.33×.

**3D bug (different root cause):** cacti were built at `x = i*0.9`, i.e. off to one side of the group origin, while the collision AABB is centred on that origin. A 3-cactus cluster's hitbox sat ~0.9 units left of the visible cacti — players jumped on the visual cue and clipped an invisible box. Fix: centre with `x = (i − (n−1)/2) * SP`, plus the same speed-aware cap. Worst-case timing window now ~132ms (~8 frames).

**Transferable lesson:** when porting or refactoring collision code, verify the hitbox and the visible geometry share an origin. That one mismatch produced a bug that read as *"the game is unfair"* rather than *"the code is wrong."*

---

## Appendix B — task list

| # | Task | Effort | Done when |
|---|---|---|---|
| 1 | Vendor three.js, GLTFLoader, fonts; repoint both files (§2.1) | 1–2h | Zero external network requests |
| 2 | Icon master + 4 exports (§2.2; no artist → generator in §2.2.1) | 1h (15m via generator) | All sizes render correctly |
| 3 | `manifest.webmanifest` + `index.html` (§2.3) | 15m | DevTools Manifest panel clean |
| 4 | `sw.js` + registration (§2.4, §2.5) | 30m | Works in airplane mode |
| 5 | Head tags, CSS hardening, safe-area (§2.5, §2.6) | 30m | No zoom/pull-refresh; HUD clear of notch |
| 6 | Touch controls rewrite, both files (§2.7) | 45m | Hold-to-duck works; jump feels instant |
| 7 | Deploy to HTTPS static host (§2.9) | 30m | Installs on a real phone |
| 8 | Verification pass (§2.10) | 1h | Every box ticked |
| — | *Phase 2 (Capacitor) and §4 contingency are deferred* | | |

**Phase 1 total: roughly one afternoon.**
