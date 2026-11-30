# davidphamle.com

Personal portfolio for David Pham Le. It's a single static page (`index.html`) using GSAP for scroll animation and Three.js for the 3D data field in the hero. Hosted on Vercel, and every push to `main` deploys automatically.

## Edit

Open `index.html`. The colour tokens are at the top of the `<style>` block:

| Token | Use | Contrast |
|---|---|---|
| `--fill` #1a56f0 | buttons, band, hover rows, contact (with white text) | 5.8:1, APCA Lc 83 |
| `--blue-text` #8cc0ff | small blue text on dark | 11.1:1 on black, 9.7:1 on cards |
| `--ash` #bdbdb5 | secondary text | 11.1:1 on black |
| `--bone` #ecece4 | body text | 17.7:1 |
| `--glow` #4d9bff | decoration only (3D field, accent bar) | n/a |

## Light and dark mode

The site follows the visitor's device setting until they press the sun/moon button in the menu, then remembers their choice. Light colours are set in `:root[data-theme="light"]`. Light-mode contrast: body text 17.5:1, grey 7.4:1, blue text 7.2:1, white on blue 5.8:1. The 3D field switches to deep blue dots in light mode.

## Animation and accessibility

- **Load:** blue wipe, the name cuts in, the band sweeps across.
- **Hero 3D field (Three.js):** moves on load, on scroll and under the cursor, then settles to still. It never animates on its own for more than about 5 seconds (WCAG 2.2.2). It fades out behind the intro text, and pauses when it's off screen.
- **Ribbon:** drifts all the time at a gentle cruising speed, and speeds up while the visitor scrolls (either direction), easing back when scrolling stops. The pause button beside it stops all movement for the rest of the visit (WCAG 2.2.2).
- **Scroll:** progress bar, section titles, experience rows, stack lanes, education cards, and the contact letters.
- **Mouse only:** case-card tilt with a light that follows the cursor, and magnetic buttons.
- **Reduced motion:** all animation is turned off and the 3D field draws one still frame.
- **Checked with axe-core** against WCAG 2.0/2.1 A and AA plus best practices, with 0 violations. Also includes a skip link, 44px+ tap targets and screen-reader hints on links that open a new tab.

## Play mode

`play/index.html` (davidphamle.com/play/) is a 3D retro-console version of the portfolio, built with Three.js r128 from cdnjs. On desktop it's a desk scene: a CRT on a stand, an 8-bit console with a top-loading slot, a corded controller and a cartridge rack. On phones (narrower than 700px or portrait) it switches to a vertical pocket handheld.

- **Look:** reflections come from a small softbox scene rendered once at load (no image assets), plus canvas-drawn wood, wall and poster textures and soft contact shadows.
- **Camera (desktop):** *Room*, *Console* and *Screen* views from the switch in the bottom-right corner or keys `1` `2` `3`. Scroll zooms.
- **HUD:** finish swatches, sound and a `?` button that shows or hides the controls card (remembered per browser). Hovering a button or cartridge shows a small tip.
- **Phone:** the handheld sits between the top bar and a cartridge tray. Tap a cartridge in the tray (or the one in the top slot) to load a project, tap the loaded one to eject. The finish button beside the tray cycles finishes.
- **Browse:** controller D-pad, A, B, SELECT and START; tap the TV screen; or the keyboard (arrows, Enter, Esc, Space, Shift).
- **Cartridges:** Sprint Rush is loaded by default, so the console boots straight into the game. Drag one from the rack into the slot to load that project, or drag the loaded one out to eject it. Clicking a cartridge also inserts or ejects it.
- **Content:** projects, career, about and contact live in the `CATS` array near the top of the script. Career entries mirror the Experience section; company logos load from `logos/`, and entries without one show initials.
- **Sprint Rush (game cartridge):** a side-scrolling delivery roguelike that lives in the `GAME` block of the script. Ten sprints: plan (pick backlog items within capacity), run (three lanes, each hit drops the last item picked), review (score and sprint goal), retro (pick one artifact). No jumping: you dodge by changing lanes, and B plays a Say-No Card. The cargo rocks as you run and swings on lane changes. Speed ramps up within each sprint and harder in later sprints. From sprint 2 a random situation can hit the team (dev on holiday, code freeze, demo day…), and from sprint 4 must-do items (CEO pet project, security patch…) are forced onto the cart; dropping one costs trust. Obstacles: stakeholders, blockers, bugs, meetings, scope creep, prod incidents and the CEO's latest idea. Sprites are original pixel art from row maps in `buildSprites`. The player's run is an 8-frame sheet facing right: in each half the planted foot travels back under the body while the other leg swings through (lifted behind, knee under the hips, knee up in front, reaching to land). The frame is picked from how far the floor has moved (`RUN_AT`, `runFrame`), so the planted foot moves with the floor at every speed instead of skating over it; on the victory screen it follows the scrolling floor stripes. The near leg is a lighter shade than the far leg. Stakeholders walk to the left with the same cycle, mirrored and trimmed to their width (their near leg is a lighter shade of their trousers). The Sprint Rush info page lists the game's tech stack as its tags. The player and the victory trophy are drawn with sprite stacking (the method of [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking), MIT): each sprite becomes a small voxel volume cut into layers that are rotated, squashed for the camera pitch and lifted 1 px. The player turns a little toward the lane he moves to, and the trophy spins. Stacked renders are cached per frame and turn step (`STK`, `renderStack`). Hits, the Definition of Done shield, coffee pickups and "No." play one-shot effects from [pixelfx](https://github.com/patch-gg/pixelfx) (MIT): hit spark, shield block, collect burst and poof. Only those four are bundled, as one minified script before the main script, and the `addFx` / `drawFx` helpers draw them into a small pixel frame that is scaled up without smoothing. Music and sound effects are synthesised with Web Audio and play only when Sound is on. A briefing screen explains the goal before the first sprint, and the run ends with a game-over or victory animation, each with its own theme. Stakeholders come in six roles (exec, sales, marketing, finance, legal, CTO) with their own looks and lines, and walk at you with their own 8-frame walk cycle: the frame is picked from the distance they have walked over the floor (`WALK_AT`, `walkFrame`), so the foot on the ground stays put instead of sliding backward. Retro cards show an icon, colour and rarity (common, rare, legendary); icons are from [Pixelarticons](https://github.com/halfmage/pixelarticons) (MIT). Button prompts follow the visitor's input: keyboard keys after a key press (Enter, Esc, Space, Shift), the console's A, B, START and SELECT after a tap or click. High scores are shared by every player (see *Leaderboard* below); offline, they fall back to this browser (`localStorage` key `dpl8-sprint-rush-scores`). Tuning tables sit at the top of the block: `REQS` (sprint goals), `ARTS` (artifacts), `EVENTS` (situations), `FORCED` (must-dos), `OBS` (obstacles), `NAMES` (backlog items).
- **3D logo shelves:** *Tech stack* and *Three countries* (About tab) show floating 3D logos on a ring instead of tag pills. Left and right (or tapping the sides of the screen) turn the ring; the channel knob and Q/E still change tab. Icons come from Simple Icons (CC0) and flags from flag-icons (MIT), stored in `logos/stack/` and `logos/flags/`; Power BI, Braze and SQL have no icon there, so they show initials. Each shelf is the `shelf` field on its item in `CATS`.
- **Links:** START on a career entry opens the company site; Contact opens email, LinkedIn or the CV.
- **Getting there:** a *Play* link in the nav, a *Play mode* button in the hero, and a floating *Play mode* button in the bottom-right corner that appears once the hero buttons scroll out of view. In play mode, *Classic view* returns to the homepage.
- **Buttons:** every button snaps in, stays down while a finger, mouse button or key is held, and springs back with a small overshoot. On the handheld the D-pad is one piece that rocks toward the pressed arm, and the A/B domes flatten as they bottom out.
- **Finishes:** eight colourways modelled on the classic handhelds: the original grey (blue lettering, magenta A/B), Berry, Grape, Kiwi, Dandelion, Teal, a see-through purple, and black with red lettering. Set in `FINISHES`; the swatches sit in the toolbar on desktop and behind the cycle button on phones.
- **Reduced motion:** ambient motion is cut back to a minimum. A screen-reader summary of the content sits in a visually hidden section.

## Performance

Play mode keeps its 3D scene light:

- **Resolution:** the pixel ratio is capped (1.5× on touch devices, 1.75× on desktop) and a governor in `loop()` steps it down by 0.25 after slow stretches (frames over ~24 ms) and back up after smooth ones. Anti-aliasing is only on for screens below 1.5× density.
- **Frame rate:** capped at about 60 fps, so 120 Hz screens don't draw every frame twice.
- **Shadows:** the shadow map is cached and redrawn only when a caster moves (`shadowSig` on each rig: buttons and cartridges on the desk; the floating handheld at most 20 times a second). Touch devices use a 1024 px map with the cheaper PCF filter, and tiny parts don't cast shadows.
- **Console screen:** its canvas texture skips mipmaps (they were rebuilt on every upload), the CRT scanlines are drawn once and stamped on, and menus redraw at 30 fps. The game redraws every frame, and any input redraws at once.

The homepage wave caps its pixel ratio at 1.5× (1.25× on phones) and stops drawing when it comes to rest or scrolls out of view.

## Company logos

The logos on the case-study cards come from each company's own website, listed in `logos/sources.json`. The **Fetch company logos** GitHub Action (`.github/workflows/fetch-logos.yml`) downloads them into `logos/` and commits them. It runs whenever `sources.json` changes, or manually from the Actions tab. If a logo file is missing, its card shows the company's initials instead.

## Favicon and link previews

- **Favicon:** `favicon.svg` (modern browsers), `favicon.ico` (16/32/48 px fallback), `apple-touch-icon.png` (180 px, iOS home screen) and `icon-192.png` / `icon-512.png` listed in `site.webmanifest`. The mark is a blue notched tile with DPL in Big Shoulders Display, drawn as outlines so it doesn't need the web font.
- **Link previews:** `og-image.png` (homepage) and `og-play.png` (play mode), both 1200×630, set through Open Graph and Twitter card tags in each page's `<head>`. After changing an image, re-scrape the link in LinkedIn Post Inspector or the Facebook Sharing Debugger, because they cache previews.

## Leaderboard

Sprint Rush high scores live in the Supabase project **portfolio** (Sydney), in the table `sprint_rush_scores`. The table has row level security on and no policies, so nobody can read or write it directly. The page calls two functions with the public publishable key:

- `sprint_rush_top(lim)` returns the top scores (name, score, sprint, won).
- `sprint_rush_submit(p_name, p_score, p_sprint, p_won)` checks the input (three letters A–Z, score 0–20,000, sprint 1–10), allows one score per visitor every 20 seconds and 30 a day (visitors are told apart by a salted hash of their IP address, never the address itself), and returns the new rank.

The same scores show on the HI SCORE poster in the room view. Supabase pauses free projects after a week with no requests, so the **Keep leaderboard awake** GitHub Action reads the board once a day. To clear a bad score, delete its row in the Supabase table editor.

