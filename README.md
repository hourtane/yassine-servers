# Yassine Stalker — Server List

Tiny admin site for managing the IPTV portal list used by the **Yassine Stalker** Android TV app.

- The server list lives in a **private (secret) Gist** as `servers.json`.
- This page (hosted on GitHub Pages) reads/writes that Gist via the GitHub API.
- The app fetches the Gist's raw URL and lets you switch between saved portals.

## Use
1. Open the Pages site.
2. Paste a GitHub token with the **gist** scope (stored only in your browser).
3. Load, add/delete servers, Save.
4. Copy the **Server List URL** into the app's Settings.

`servers.json` schema:
```json
{ "servers": [ { "id": "1", "name": "Main", "portal": "http://host/c/", "mac": "00:1A:79:00:24:93" } ] }
```
