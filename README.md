# mqtt-tile-world

A lightweight, single-file multiplayer shared tile canvas built with vanilla HTML, CSS, and JavaScript, synchronized in real time over **MQTT over WebSockets**. Released as an open playground under the **MIT License** for everyone to jump in, play, and remix.

> **Quick Solo Test:** You don't need a second player to test multiplayer sync—just open `index.html` twice (in two browser tabs, two windows, or two different browsers). Each tab gets its own `user_xxxxx` ID, letting you test live cursors, tile drawing, chat, and Tic-Tac-Toe sync on your own.

## Features

* **Shared Pixel Tile World:** `40 × 25` tile grid (`16×16` world units per tile) rendered at `320×200` with a 7-color palette (`#ef4444`, `#f59e0b`, `#10b981`, `#3b82f6`, `#8b5cf6`, `#ec4899`, `#ffffff`).
* **Camera Panning & Touch Modes:** Pan across the world with `Shift + Drag` on desktop or toggle between **Mode: Scroll** and **Mode: Draw** for touch devices.
* **Live Cursors & Presence:** Throttled cursor position updates, a 3-second heartbeat, Last Will (`will`) disconnect handling, and a live active-users coordinate list (with a 15-second inactivity timeout).
* **Live Name Updates:** Changing your display name updates your active presence and retroactively updates your name on existing chat messages and painted tile ownership metadata.
* **Shared Tic-Tac-Toe Board:** An interactive `3×3` board drawn in the bottom-right corner (`x: 250–310`, `y: 130–190`) synced across connected clients.
* **Mini Chat & World Reset:** Real-time chat (keeping up to 50 recent messages in memory) plus a **Reset Everything** button that clears local state and publishes a retained reset message.

## How It Works

Everything lives in `index.html`:

1. Each browser tab generates a random client ID (`user_xxxxx`) and connects to `wss://broker.hivemq.com:8884/mqtt` via `mqtt.min.js`.
2. Clients subscribe to a shared topic (`my/secret/tile/world/v7/x8f72j9a-channel`) and request state sync (`request_sync` / `full`) upon connecting.
3. Actions such as painting tiles (`tile`), moving cursors (`cursor`), renaming (`name_change`), chatting (`chat`), playing Tic-Tac-Toe (`ttt`), and resetting (`reset`) are broadcast as JSON payloads.

## Running Locally

No build step or backend server is required:

1. Download or clone `index.html`.
2. Open `index.html` in any modern web browser (or serve it with a simple static server such as `python3 -m http.server`).
3. Open a second tab or browser window side-by-side to test live multi-user sync yourself, or share the page with others.

## Play & Remix

This project is shared as a fun, lightweight multiplayer playground—feel free to open `index.html`, jump in with friends, fork the repo, and build your own twists on the tile world, chat, or mini-games.

## Notes & Caveats

* **Public Broker & Topic:** By default, the app uses a public HiveMQ WebSocket broker and a hardcoded topic string. If you want a private room or higher reliability, change the `topic` constant (and broker URL if desired) in `index.html`.
* **No Server Persistence:** State is synced peer-to-peer through pub/sub messages and reset broadcasts rather than stored in a database, and conflicting edits use last-message-wins ordering.

## License

MIT License
```[cite: 1]

Catching things like that before publishing is why testing your own docs matters. Ready to commit `index.html` and `README.md` in GitHub Desktop?[cite: 1]