# 🕯️ The Lighthouse Keeper — A Point-and-Click Mystery

A complete, original point-and-click adventure game, built as a single
self-contained HTML file. No server, no internet, no downloads — it plays
offline, straight from its own files.

Entry for make.fun's "Make the best point and click game" bounty
($100, 50 places paid).

## How to open it

1. Open `game/index.html` in Chrome (or any modern desktop browser) by
   double-clicking it, or drag it into a browser window.
2. Click **▶ Click to Begin**.
3. That's it. No installation, no account, no network connection.

## The story

Night falls on the cliff. The great lamp is dark, rain is coming down, and a
ship is sailing straight for the rocks. You are **Old Bram**, keeper of the
light for forty years. Find what you need, and relight the lighthouse —
before it's too late.

## How to play

- **Click the glowing hotspots** to explore: the brass lantern by the door,
  the old sea chart on the cottage wall, the locked supply chest, Old Bram
  himself, and the lighthouse lamp. Hovering a hotspot highlights it and
  shows its name.
- **Collect items** into your pockets (the strip at the bottom).
- **Use items**: click an item in your pockets to pick it up, then click
  where it belongs.
- **Read the hint line** under the dialogue box — it always tells you the
  next step. The whole game takes about 2 minutes.

### The puzzle, step by step

1. Click the **Brass Lantern** by the cottage door → you take the Oil Lamp.
2. Click the **Old Sea Chart** → the Brass Key is hidden behind it.
3. Click the **Brass Key** in your pockets, then the **Supply Chest** →
   it opens and you find the Oil Can.
4. Click the **Oil Can**, then the **Oil Lamp** in your pockets → the
   lamp is filled and lit.
5. Click the **Oil Lamp**, then the **Lighthouse Lamp** → the beam sweeps
   out, the ship turns away from the rocks, and you win!

The end screen shows your click count and time, with a **Play Again**
button to restart.

## What's inside

- `main.ts` — the entrypoint: copies `game/` and `screenshots/` to the
  output folder and writes `dossier.json` with the vendored make.fun
  library (`vendor/makefun-game.ts`, copied from the bounty kit unchanged).
- `game/index.html` — the entire game: painted night scene (lighthouse,
  cliff, sea, rain, moon), the keeper character, hotspots, dialogue,
  inventory, puzzle logic, and win state. All art is inline SVG, all
  styling is inline CSS, all logic is inline JavaScript. The only sounds
  are tiny beeps generated in code with WebAudio — there are no audio
  files, no images, no fonts, and no network requests of any kind.
- `screenshots/` — 1280×800 renders of the real game running in Chrome:
  - `01-opening-scene.png` — the opening scene: keeper, hotspots,
    dialogue, inventory
  - `02-dialogue.png` — a dialogue line (finding the Brass Key)
  - `03-item-collected.png` — items collected in the inventory strip
  - `04-win-state.jpg` — the win state: lighthouse lit, beam sweeping,
    ship safe, "The End" screen

## How it was built

The game was designed and written with the help of an AI coding agent
(Muse), then playtested end-to-end in headless Chrome with real clicks:
lamp → key → chest → oil → lamp → lighthouse → win, with zero console
errors. Screenshots were captured from the live game, not mocked up.
The `?shot=win` URL parameter (used only for the win screenshot) presets
the win state for capture; normal play starts from the title screen.
