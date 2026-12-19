# HomeLab Dashboard

Terminal-style minimal dashboard. A single static `index.html` (no framework, no build step).

![Round corners on image](https://github.com/user-attachments/assets/a6517689-8f78-4f50-8b1e-2c87c3ff28b8)


## Features

- Dark/Light (Paper Terminal) theme with persistent storage

- Real-time service status: ONLINE, OFFLINE, TIMEOUT

 ## Keyboard navigation:

- ↑/↓ → navigate

- Enter → open service

- Ctrl+Shift+M → toggle theme

- ? → help


## Setup

```
git clone https://github.com/yourusername/homelab-dashboard.git
cd homelab-dashboard/homelab-website
python3 -m http.server
```

Or just open `homelab-website/index.html` in a browser.

## Configuration

Edit `SERVICES` (and `IP_ALIASES`) in the `<script>` at the bottom of `homelab-website/index.html`:
```
const SERVICES = [
  { name: "Jellyfin", url: "http://192.168.1.200:8096", address: "dell:8096" },
  { name: "qBittorrent", url: "http://192.168.1.200:8080", address: "dell:8080" },
]
```
