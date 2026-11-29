# WireGuard monitor for Node-RED Dashboard 2

A single-tab Node-RED flow that watches the WireGuard peers on your router (OpenWrt, Teltonika RutOS or any Linux box) and shows them on a Dashboard 2 page.

![Dashboard](wireguard-monitor.gif)

▶ Demo video: https://www.youtube.com/watch?v=xBRzbCC34a4

## Features

- **Peers table:** tunnel and endpoint IP, current rate, a 24-hour traffic graph, total traffic, last handshake, time online today and status for each peer.
- **Fast dashboard, quiet log:** the dashboard shows a disconnect within about a minute, but the event log and notifications only record it once the peer has stayed offline for 10 minutes (adjustable per device). A sleeping phone doesn't spam your log or your Telegram.
- **7-day heatmap:** hours online per peer per day, plus connections and disconnections per day.
- **Event log:** connect and disconnect (with how long the previous state lasted), endpoint changes (new public IP) and router outages.
- **Live topology:** orbiting icons for the peers that are currently online.
- **Notifications:** sent on a separate output, with a ready-made formatter for `node-red-contrib-telegrambot`. You can also wire the output to ntfy, e-mail or anything else.
- **Daily logs and CSV export:** daily NDJSON log files are kept for 62 days, and the CSV export opens directly in Excel.
- **Multiple routers** on one dashboard.
- **English and Hungarian UI:** switchable on the dashboard.
- **Demo mode:** generated data, so you can try the flow without a router, or take screenshots without showing your real peers.
- **No extra Node-RED packages:** apart from Dashboard 2, the flow uses only the built-in `exec` node and the system `ssh` client.

| 7-day view | Log download | Mobile |
|---|---|---|
| ![7 days](screenshot-7days.png) | ![Export](screenshot-export.png) | ![Mobile](screenshot-mobile.png) |

## Tested with

| Component | Status |
|---|---|
| Node-RED 4.x + Dashboard 2 (`@flowfuse/node-red-dashboard` 1.36.1) | Tested |
| Teltonika RutOS router (RUTX10), SSH key with dropbear | Tested on real hardware |
| Node-RED in Docker on a Synology NAS | Tested |
| OpenWrt | Not tested yet. It should work the same way, because it uses the same dropbear SSH server as RutOS. |
| Other Linux servers (OpenSSH), `"mode":"local"` | Not tested yet. Feedback is welcome. |

## Requirements

- Node-RED 3.x or 4.x
- [`@flowfuse/node-red-dashboard`](https://flows.nodered.org/node/@flowfuse/node-red-dashboard) (Dashboard 2)
- The `ssh` and `ssh-keygen` commands where Node-RED runs. The **2. Test connection** button tells you if they are missing.
- A router where `wg show all dump` works over SSH, as root (OpenWrt, RutOS, most Linux distributions).

## Installation

1. Menu → **Import** → paste `node-red-wireguard-monitor.json` → **Import** → **Deploy**.
2. Open `http://<node-red>:1880/dashboard/wireguard`. Demo mode is on by default, so you should see data within a few seconds.

The flow contains its own Dashboard 2 page, group, base and theme. If you already have a dashboard, open the imported **WireGuard** page settings, select your existing base and theme, and delete the extra ones.

## Configuration

Double-click the **WireGuard** tab → **Environment Variables**.

| Variable | Example | Meaning |
|---|---|---|
| `WG_ROUTERS` | `[{"id":"home","name":"Home router","host":"192.168.1.1","user":"root","port":22,"mode":"ssh"}]` | List of routers. With `"mode":"local"`, Node-RED runs `wg` itself (it needs root or CAP_NET_ADMIN for that). |
| `WG_PEER_NAMES` | `{"<public key>":"Laptop"}` | Friendly names. Peers without a name show the first 6 characters of their key. |
| `WG_DATA_DIR` | `/data/wireguard/` | Folder for the logs, the state file and the SSH key. |
| `WG_SSH_KEY` | *(empty)* | Path of the private key. Empty means `WG_DATA_DIR/ssh/wg_monitor`. |
| `WG_LANG` | `en` | Default language (`en` / `hu`). It applies to the dashboard, notifications, the CSV export and node status texts. |
| `WG_TZ` | `Europe/Budapest` | Time zone for day boundaries. Empty means the server's time zone. |
| `WG_ONLINE_WINDOW` | `180` | A handshake within this many seconds counts as online. |
| `WG_CONFIRM` | `600` | A disconnect is logged and notified only after this many seconds of continuous offline. The dashboard shows it right away. |
| `WG_CONFIRM_PEERS` | `{"Office router":120}` | Per-device override of `WG_CONFIRM`, e.g. a shorter wait for always-on routers. |
| `WG_NOTIFY` | `offline,online,router` | Which events send notifications. `endpoint` is also available. |
| `WG_NOTIFY_MUTE` | `["Phone"]` | Peers that never send notifications. |
| `WG_TELEGRAM_CHATID` | `123456789` | Chat ID for the **Telegram formatter** node. |
| `WG_EXPORT_TOKEN` | *(empty)* | If set, the CSV download requires `?token=...`. The dashboard adds the token automatically. |
| `WG_DEMO` | `true` | Generated data. Set it to `false` once `WG_ROUTERS` is set. |

## SSH key setup

1. Press **1. Create SSH key**. The Debug panel shows a line like this:
   ```
   command="wg show all dump",no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty ssh-ed25519 AAAA... wg-monitor
   ```
2. Log in to the router (`ssh root@192.168.1.1`) and append that line to the authorized keys file. Use single quotes around the line:
   - **OpenWrt / Teltonika RutOS (dropbear):**
     ```
     echo 'PASTE THE LINE HERE' >> /etc/dropbear/authorized_keys
     chmod 700 /etc/dropbear
     chmod 600 /etc/dropbear/authorized_keys
     ```
   - **Other Linux (OpenSSH):** append the line to `~/.ssh/authorized_keys` of a user that can run `wg`.
3. Press **2. Test connection**. If it works, you will see `OK: the connection works.`
4. Set `WG_DEMO` to `false` and deploy.

The `command="..."` prefix restricts the key on the router: even if someone gets hold of it, it can only run `wg show all dump`. It cannot open a shell or change anything.

### Troubleshooting

| Message | Fix |
|---|---|
| `ssh: not found` | Install an SSH client in the Node-RED environment. |
| `Permission denied (publickey)` | The line is missing from the router, or the permissions are wrong. Repeat step 2. |
| `Host key verification failed` | The router's host key changed (e.g. after a reset). Delete `WG_DATA_DIR/ssh/known_hosts`. |
| Node status `Not responding` | The error text is shown on the dashboard under the header. |

## How online / offline works

WireGuard has no "connect" or "disconnect" events, so the flow keeps two kinds of status.

**Live status (dashboard):** a peer is **online** if its last handshake is younger than `WG_ONLINE_WINDOW` (default 180 s). For peers where the router has PersistentKeepalive set, the received byte counter is watched too: if it stops growing for about 3 keepalive periods, the peer shows as offline right away. The dashboard reacts within about a minute.

**Confirmed status (event log, notifications, online time):** a disconnect only counts once the peer has been offline continuously for `WG_CONFIRM` seconds (default 600). It is then logged with the time it actually went offline. A reconnect is logged and notified immediately.

Why the wait? A sleeping phone often sends nothing for several minutes, even with PersistentKeepalive, because the OS pauses the VPN app to save battery. On the dashboard it briefly shows as offline. In the log and on Telegram it stays connected. For always-on devices you can use a shorter wait with `WG_CONFIRM_PEERS`, e.g. `{"Office router": 120}`.

## Notifications

Output 2 of the **WireGuard logic** node sends `msg.payload` as plain text, plus `msg.kind` (`offline` / `online` / `endpoint` / `router`) and `msg.peer`. The **Telegram formatter** node converts it for the `node-red-contrib-telegrambot` sender node. Wire it to your own sender node and set `WG_TELEGRAM_CHATID`.

## Security notes

- Like every Node-RED `http in` endpoint, the CSV export (`/wireguard/export`) has no password by default. Protect your dashboard (`httpNodeAuth` in `settings.js`, or a reverse proxy), or set `WG_EXPORT_TOKEN`.
- `wg show all dump` also prints the router's private key. The flow reads it over SSH but never stores or displays it.
- Logs contain peer names and public endpoint IPs. Keep `WG_DATA_DIR` private.

## Files

| File | Content |
|---|---|
| `wg_YYYY-MM-DD.ndjson` | Events of the day, kept for 62 days. |
| `wg_state.json` | Current state, daily statistics and the 24 h traffic history. |
| `ssh/wg_monitor`, `ssh/known_hosts` | SSH key and the router's host key. |
| `wgdemo_*` | The same files for demo mode. |

## Support

This is a free hobby project, and support is **best effort**. Bug reports and questions are welcome as GitHub issues or on the Node-RED forum, but I can't promise a quick answer or a fix. Please include your router model, your Node-RED and Dashboard 2 versions, and the error text shown on the dashboard.

## About this project

The flow was designed and tested by me on my own equipment. Most of the code was written with AI assistance (Claude by Anthropic).

## Magyarul röviden

Node-RED (Dashboard 2) flow a WireGuard kapcsolatok figyelésére Teltonika RutOS, OpenWrt vagy Linux routeren. A felület magyarul is elérhető: a `WG_LANG` változó legyen `hu`, vagy használd a műszerfal HU/EN kapcsolóját. A beállítás lépései megegyeznek a fenti angol leírással. Ingyenes hobbiprojekt, a támogatás „best effort” alapon működik: a kérdéseket és hibajelentéseket szívesen fogadom, de gyors választ nem tudok ígérni.

## License

MIT, see [LICENSE](LICENSE). Provided "as is", without warranty of any kind.

"WireGuard" is a registered trademark of Jason A. Donenfeld. This project is not affiliated with or endorsed by the WireGuard project.
