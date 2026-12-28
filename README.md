# Sus Ship 3D V3.2 — GitHub Pages

This is a static HTML game intended to be hosted directly from a GitHub repository with GitHub Pages. No Vercel configuration, build command, or GitHub Actions workflow is required.

## Publish

1. Create a **public** GitHub repository (the standard GitHub Free plan supports Pages for public repositories).
2. Extract this ZIP and upload the files inside this folder to the **root** of the repository. `index.html` must be at the repository root.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. When GitHub finishes publishing, open the site URL shown on the Pages settings screen. It normally looks like `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

To update the game later, replace `index.html` in the repository and commit the change to `main`. GitHub Pages will publish the new version automatically.

## Multiplayer notes

- GitHub Pages hosts the website files only. PeerJS handles browser-to-browser connections.
- The player who creates a private room is the host. Their browser must remain open and connected for that room to operate.
- Quick Match uses one shared room (`PUBLIC1`), not a global matchmaking service. The first player to create that room becomes its host.
- Voice chat requires a supported browser and microphone permission. GitHub Pages is served over HTTPS, which modern browsers require for microphone access.
- Three.js and PeerJS load from public CDNs, so players need an internet connection.

## Files

- `index.html` — the game.
- `.nojekyll` — disables Jekyll processing for the static site.

## Testing

The inline JavaScript passed a Node.js syntax check and the ZIP archive was integrity-checked. The game has not been live-tested with multiple browsers/devices. Test a room with at least two devices after publishing.
