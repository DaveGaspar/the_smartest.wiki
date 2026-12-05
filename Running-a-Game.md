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

Players normally join over the laptop's Wi‑Fi. To let them join from mobile data or any other network,
put the server on the internet with a free Cloudflare Quick Tunnel.
The laptop needs an internet connection; the game, database and uploads stay on the laptop.

1. Install `cloudflared` once. Windows: `winget install --id Cloudflare.cloudflared`.
   Linux: install the `cloudflared` package from Cloudflare's downloads page.
2. Start the tunnel and leave the window open:
   `cloudflared tunnel --url http://localhost:3000` (use your `PORT`). It prints an address like
   `https://some-random-words.trycloudflare.com`. The address is new every time you start it.
3. Put that address in `.env` as `PUBLIC_URL=https://some-random-words.trycloudflare.com` and start the
   server with the start script (not `npm run dev`). The startup output shows it under
   *Players from anywhere*.
4. The lobby QR code, the corner QR code and the join address in the lobby panel of Live control
   now show the public address. The dashboard and admin can stay on `localhost`.

Before the event:

- **Change the admin PIN.** Through the tunnel, `/admin` can be reached from the internet. Login
  attempts are rate-limited per visitor IP address.
- Clear the Wi‑Fi hint in Admin → Settings if players don't need the network name.
- Quick tunnels are meant for testing: there is no uptime guarantee and they allow 200 requests at
  once, which is plenty for 12 players. A phone that drops reconnects by itself.
- For an address that never changes, use a named Cloudflare tunnel with your own domain and set
  `PUBLIC_URL` once.
- Leave `PUBLIC_URL` empty to go back to the LAN address.
