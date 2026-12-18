# EST Dealopoly

A standalone, browser-hosted Dealopoly game. The game UI, gameplay code, and PeerJS client library are bundled in `index.html`; there is no build step, database, or application API to configure.

## Run locally

### With Node.js (included helper server)

Requires Node.js 18 or newer. No packages need to be installed.

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000). To use another port, set `PORT` before starting:

```bash
PORT=8080 npm start
```

### With another static server

Any static HTTP server can serve this directory. For example:

```bash
python3 -m http.server 3000
```

Then open [http://localhost:3000](http://localhost:3000).

> Serve the game over HTTP/HTTPS rather than opening `index.html` with `file://`. This gives browser networking features a consistent origin.

## Deploy

### GitHub Pages

1. Push this project to a GitHub repository with `index.html` at the repository root.
2. In **Settings → Pages**, choose **Deploy from a branch**.
3. Select the branch (usually `main`) and the **`/ (root)`** folder, then save.
4. GitHub Pages will publish the site at the URL shown in the Pages settings.

No build command is needed. Commit `index.html`, `README.md`, `.gitignore`, `package.json`, and `server.js`; do not commit `node_modules`.

### Render

This is a static site. The simplest Render option is a **Static Site** with:

- **Build command:** leave blank
- **Publish directory:** `.`

Alternatively, create a **Web Service** using Node 18+ and use:

- **Build command:** `npm install`
- **Start command:** `npm start`

The included `server.js` reads Render's `PORT` environment variable automatically. No dependency installation is required for the helper server, so `npm install` only validates the project metadata.

## Multiplayer / PeerJS caveat

Single-device play is self-contained. For remote players on different devices, the host browser tab is the authoritative game server and peers connect using WebRTC through PeerJS signaling infrastructure. That means remote multiplayer requires:

- outbound access to the default PeerJS broker and its STUN/TURN services;
- a network/browser configuration that permits WebRTC; and
- the host tab to remain available (game state is browser-hosted, not stored in a shared backend).

If your deployment needs a controlled signaling service, the game supports supplying a PeerJS broker endpoint with the `broker` query parameter (for example, `?broker=your-broker.example.com`). A custom PeerJS broker is **not** included in this repository.

## Project files

- `index.html` — the complete game; copied unchanged from the supplied source.
- `server.js` — dependency-free local/Render static preview server.
- `package.json` — `npm start` convenience command.
