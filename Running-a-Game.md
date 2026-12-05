# Running a Game

## Which screen goes where

| Screen | URL | Device |
|---|---|---|
| **Dashboard** | `http://<laptop-IP>:3000/` | The laptop, shown full screen on the projector or TV |
| **Admin** | `http://<laptop-IP>:3000/admin` | A tablet (or a second laptop / the same laptop in another window) for the host |
| **Player** | `http://<laptop-IP>:3000/play` | Each contestant's phone — they scan the QR code on the dashboard |

The server prints the exact URLs when it starts. Use the laptop's LAN address, not `localhost`,
on every device except the laptop itself.

## Event-day checklist

**The day before**
- [ ] Questions, topics and decipher words are ready (Admin → Question bank / Topics / Decipher words).
- [ ] Do a full test game with the bots: `npm run bots -- --url http://localhost:3000 --players 12`
      (see [Development](Development#bots)). The **Demo game** preset in Settings makes it quick.
- [ ] Export a backup (Admin → Import & backup → Export backup) and copy it to a USB stick.
- [ ] Change the admin PIN if it is still `1234` (Admin → Settings → Host PIN).

**At the venue**
- [ ] Connect the laptop to the projector. Set the display to *Extend* or *Duplicate*.
- [ ] Put the laptop on mains power and turn off sleep/screen saver.
- [ ] Connect the laptop **and all phones to the same Wi‑Fi**. Avoid guest networks: they often block
      devices from seeing each other. A phone hotspot or a small dedicated router works well; it
      doesn't need internet.
- [ ] Start the game: `scripts\setup\start-windows.bat` or `./scripts/setup/start-linux.sh`.
- [ ] Check the firewall allows the port (the setup script adds the rule; see
      [Troubleshooting](Troubleshooting#phones-cant-connect) if phones can't connect).
- [ ] On the laptop, open the **dashboard** (`/`) on the projector screen, press **F11** for full
      screen, and **click once to enable sound**.
- [ ] On the tablet, open **`/admin`** and log in with the PIN. Check the header says
      *Dashboard connected*.
- [ ] Start a game: **New game** (wizard) or **Quick game**. The lobby with the QR code appears on the
      dashboard.
- [ ] If the laptop has several network addresses, pick the right one under
      *IP address in the QR code* (Live control, lobby).
- [ ] Test with your own phone: scan the QR code, join, then remove yourself with the kick button next to your name.

**Players joining**
- [ ] Ask players to scan the QR code (or type the address shown under it) and enter a name.
- [ ] Watch the player tiles appear on the dashboard and the counter on the admin.
- [ ] Remind players to keep their phone screen on. If a phone locks or the page reloads, the
      player comes straight back to the right screen.
- [ ] Press **Start the game** when everyone is in. Nobody can join after this.

**During the game**
- The host drives everything with the big button at the bottom of Live control. See the
  [Admin Guide](https://github.com/DaveGaspar/the_smartest/blob/main/docs/ADMIN_GUIDE.md) and the [cheat sheet](https://github.com/DaveGaspar/the_smartest/blob/main/docs/ADMIN_CHEATSHEET.md).

**Afterwards**
- [ ] The final standings are saved in Admin → History.
- [ ] **Export a backup** (Admin → Import & backup).
- [ ] Press **Close game** in Live control to return the dashboard to the title card.

## Players on other networks

Players normally join over the laptop's Wi‑Fi. The start scripts also put the game on the internet
through a free Cloudflare Quick Tunnel, so players can join from mobile data or any other network.
The game, database and uploads stay on the laptop.

1. `cloudflared` gets installed by the setup script, or by the start script the first time if it's
   missing (Windows: winget, may show an administrator prompt; Linux: `~/.local/bin`, no sudo). By hand:
   `winget install --id Cloudflare.cloudflared`, or the `cloudflared-linux-*` binary from Cloudflare's
   GitHub releases.
2. **Change the admin PIN** from `1234`. The tunnel puts `/admin` on the internet, so it doesn't start
   while the PIN is still the default. Login attempts are rate-limited per visitor IP address.
3. Start the game with the start script as usual. A few seconds after the LAN addresses, the console
   prints `Tunnel ready. Players from anywhere (shown in the QR code): https://….trycloudflare.com/play`.
   The lobby QR code, the corner QR code and the join address in Live control switch to it by
   themselves. The address is new every time you start.

Good to know:

- No internet, or `cloudflared` not installed: the console says so and players join over the Wi‑Fi as
  before. To skip the tunnel on purpose, start with `--no-tunnel`.
- If the console says `cloudflared stopped`, players on other networks are cut off. Restarting the
  start script gives a new address, and once the game has started, phones that joined through the old
  address can't get back in (joining is only open in the lobby). For an important event, use a fixed
  address (last point below).
- Clear the Wi‑Fi hint in Admin → Settings if players don't need the network name.
- Quick tunnels are meant for testing: there is no uptime guarantee and they allow 200 requests at
  once, which is plenty for 12 players. A phone that drops reconnects by itself.
- For an address that never changes, set up a named Cloudflare tunnel with your own domain and put its
  address in `.env` as `PUBLIC_URL`. The start scripts then don't start a quick tunnel.
