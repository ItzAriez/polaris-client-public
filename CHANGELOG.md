# Changelog

Every version of Polaris Client, newest first. The client shows the same entries on its
"Changelog" page. Installers of the newest version: [Releases](https://github.com/ItzAriez/polaris-client-public/releases).

## 3.2.9 – Polaris in the browser (2026-12-29)

**New**

- Browser version: the Polaris menu now also runs on kirka.io in Chrome, Edge, Opera or Firefox, no download of the client needed (userscript for Tampermonkey or Violentmonkey)
- Polaris CSS: crosshair, HUD, chat, kill feed and menu colours as a plain CSS file; with Stylus every option gets its own slider

**Improved**

- The browser version gets the same live updates as the client: themes, texts, news and feature switches show up without reinstalling
- Both browser files update themselves when a new version comes out

## 3.2.8 – Open all chests at once, Bolt prices, fullscreen skin editor (2026-12-29)

**New**

- Chest Opener: "Open all chests" opens every chest in your inventory in one go, however many there are
- Every drop shows up in game at the bottom left, like in Dawn; Mythical and Paranormal drops get confetti
- After a run you get a summary of everything you got, sorted by rarity
- Skin editor has a Fullscreen button: only the editor is shown, Esc goes back

**Improved**

- Skin Catalog uses the Bolt price list for prices and also shows the other price lists
- Skin Catalog refreshes by itself, so new skins show up without an update
- Skin Catalog shows where a skin comes from (chest or card) when Kirka says so
- A new skin in the editor starts empty, like on Skindex

**Fixed**

- Chest Opener asks Kirka once more before it stops, so no chest is left behind

## 3.2.7 – Skin Catalog, chest opener without setup, 10 themes (2026-12-29)

**New**

- Skin Catalog page instead of the inventory: click a skin to see it large, zoom in, and go through the list with the arrow keys
- Ten new menu themes; each one has its own layout, frame, shapes and colours

**Improved**

- Chest Opener works right away: it finds Kirka's routes by itself, nothing has to be opened by hand first
- Chest Opener has a Refresh button and shows every opened item as it comes in
- FPS Booster: GPU raster threads and zero-copy upload, Chromium background services switched off, higher process priority for the whole client
- If the client does not start cleanly twice in a row, the GPU part of the booster switches itself off
- The side menu is grouped into Game, Extras and Client
- Themes from older versions are mapped to the closest new one automatically

**Fixed**

- Chest Opener no longer mistakes an empty Kirka list for the inventory
- Chest Opener never calls Kirka routes that change your loadout

## 3.2.6 – Background Chest Opener (2026-12-27)

**New**

- Chest Opener page: opens your chests and character cards in the background while you play, with Start/Stop, chest choice, counts, progress, received items and history

**Improved**

- The opener keeps running with the menu closed and during matches, and continues by itself after a page reload
- One chest at a time with a delay; it slows down when Kirka asks it to
- Item names, rarities and images come from Kirka's answer and the client's item database

## 3.2.5 – No website links (2026-12-27)

**Improved**

- The download website has been retired; the client no longer links to it
- The release page only offers the newest version

## 3.2.4 – Discord Rich Presence set up by the client team (2026-12-27)

**Improved**

- Discord Rich Presence now uses the application set up by the client team; there is no Application ID field to fill in anymore

## 3.2.3 – Automatic notice for every new version, English website (2026-12-26)

**New**

- The client checks for new versions by itself and shows "Update available" on the General and Changelog pages, with a download button

**Improved**

- The download website, changelog and release notes are now fully in English

## 3.2.2 – Readable Skin Catalog details, new features without a new installer (2026-12-26)

**New**

- New features from the Polaris team can now arrive as signed code with the normal live updates, without installing a new version

**Improved**

- Skin Catalog: the item detail panel uses the full width, with labels on the left and values on the right, and stacks below the list on small menus
- Skin Catalog: larger text in the value section; values appear as "Price list" and "Item database" without links to other websites

**Fixed**

- Skin Catalog: details were squeezed into narrow columns, so text showed one letter per line

## 3.2.1 – Profile delivery fix, item details in the Skin Catalog (2026-12-26)

**New**

- Skin Catalog: a picture for every item plus creator, copies owned by players, unit limit, release date, weapon and item kind (from Kirka's public item list)
- Skin Catalog: search also finds weapons and creators; sort by copies owned or release date

**Fixed**

- Player profile changes (roles, badges, name styles) reach every client again: updates and downloads now come from the public repository ItzAriez/polaris-client-public instead of a private one that other players could not read

## 3.2.0 – Skin Catalog, download website, profile fixes (2026-12-26)

**New**

- Skin Catalog in the Inventory: every Kirka skin with rarity, type, how to get it and a community value estimate; your own items are marked, works offline from the last download
- General page: "Download & status page" opens the official website in a separate window without access to your game session

**Improved**

- Changes published by the owner arrive within about 30 seconds; after errors the client waits longer between checks, up to 5 minutes
- Customization page shows which profile data is installed and where it is visible

**Fixed**

- Your short player ID in the lobby (for example #ABC123) is no longer styled like a player name
- Name styles only apply to real player names, never to IDs, buttons or labels

## 3.1.0 – Live updates, Client Themen, FPS Booster (2026-12-22)

**New**

- Client Themen: 56 complete menu themes that change colours and structure (navigation placement, frame, shapes, cards, active marker, texture, header, density, footer)
- FPS Booster: render resolution and performance graphics set between matches, game mode during matches, dedicated GPU, smoother memory cleanup, no background throttling, higher process priority
- Feature cards with icons, badges, setting groups and a "More settings" section; switched-off features show only their header
- Search shows a clear empty state with "Clear search"
- New features appear only after the client team releases them; until then they do not exist in the menu, search, presets or exports

**Improved**

- Clients notice owner changes within about 15 seconds through GitHub, without a rate limit and without stale CDN copies
- Client Editor can fine-tune the menu structure of the active theme
- General now only shows news, links, client information, update status and diagnostics; feature switches live on their own pages
- Menu texts, icons and card order can be adjusted by the client team and change live
- Horizontal tab bars scroll with the mouse wheel and arrow keys
- Electron 45 with all settings, inputs and messages checked against strict schemas
- Updates are rejected with a clear reason (key, signature, schema, version, assets) and roll back automatically if the new version crashes
- Sound packs: 5 MB per sound, 100 MB per pack, the audio type is checked from the file content
- Recorder reports a full disk at once and stops cleanly
- The page agent talks to the client only over a checked message protocol with a per-load key

**Fixed**

- Owner changes now really reach every client: published files are uploaded automatically and read at the exact commit
- "Open download page" for client updates now opens the published download link
- A broken page load shows an error page with Retry instead of a blank window

## 3.0.0 – Client 3.0 (2026-12-20)

**New**

- Skin Studio in the Skindex layout: tool column, paint directly on the 3D model with a texel grid, color wheel, body part toggles, templates, versions and trash
- Use saved skins in the game: replaces the lobby and match character texture locally
- New menu design: opaque graphite pill dashboard with the page list on the left, rounded page panel, search pill and status pill
- Crosshair JSON import/export

**Improved**

- One menu design instead of six styles; old bundles with a retired style still load
- Every page and switch is checked by the automated end-to-end run

**Fixed**

- Desktop and app-menu entry is renamed correctly to the published client name

## 2.0.0 – Client 2.0 (2026-12-13)

**New**

- Live CSS editor with validation, formatting, import/export and saved presets
- Local playtime statistics with daily, weekly and monthly totals plus recent sessions
- Configuration profiles: save, apply, rename, export and import complete settings
- Screen recorder with quality, frame rate, optional microphone, pause and recording management
- Changelog page fed by the client build itself
- polaris:// deep links for game and profile pages with strict validation
- Optional network-level ad blocker, off by default

**Improved**

- Resource swapping and ad blocking now share one request pipeline with Kirka domains exempt from blocking
- Statistics and recorder state are kept in the Electron main process, not in the game page

## 1.0.0 – Initial release ()

**New**

- Feature registry with isolated, toggleable features
- Crosshair editor, HUD widgets, visuals and player customizations
- Custom CSS, userscripts, resource swapper and Discord rich presence
- Signed feature bundles and native update checks
