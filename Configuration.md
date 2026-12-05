# Configuration

## `.env` (repository root)

Created by the setup script from `.env.example`. Restart the server after changing it.

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `3000` | Port for everything (dashboard, admin, players, API). The server listens on all interfaces. |
| `ADMIN_PIN` | `1234` | PIN for `/admin`. Once you change the PIN in Admin → Settings, that one wins and this value is ignored. |
| `DATA_DIR` | `./data` | Where the database (`game.db`), media (`uploads/`) and the token key live. Relative paths are relative to `apps/server`. |
| `CLIENT_PORT` | `5173` | Development only: the Vite dev server port. |
| `PUBLIC_URL` | empty | A fixed address players open when they are not on your Wi‑Fi, e.g. a named tunnel with your own domain. When set, the start scripts don't start a quick tunnel, and the QR codes and the join address show it instead of the laptop's LAN address. See [Players on other networks](Running-a-Game#players-on-other-networks). |
| `TUNNEL` | empty | `1` starts a Cloudflare quick tunnel with the server and uses its address as `PUBLIC_URL`. Needs `cloudflared`; skipped while the admin PIN is the default. The start scripts set it unless you pass `--no-tunnel`. |

Real environment variables override `.env`.

## Game settings (Admin → Settings)

Settings are saved in the database and copied into each new game when it's created, so changing them
doesn't affect a game in progress. The new-game wizard starts from these values and saves any
changes you make there.

| Setting | Default | Notes |
|---|---|---|
| Title (Armenian / English) | Ամենախելացին / The Brainiest | Shown on the dashboard and phones |
| Wi‑Fi hint (Armenian / English) | empty | Shown in the lobby under the QR code, e.g. the network name |
| Maximum players | 12 | |
| Carry scores between rounds | off | Off: each round is ranked by its own score. On: rankings use the running total |
| **Round 1** — number of questions | 18 | |
| Time per question (s) | 15 | |
| Close when everyone has answered | on | |
| Players who advance | 6 | Must be less than the maximum players |
| **Decipher** — time limit (s) | 90 | |
| **Round 2** — number of circles | 2 | Each player gets one turn per circle |
| Topics per circle | 6 | Must be at least the number of round 1 qualifiers |
| Turn length (s) | 60 | |
| Show the question on the dashboard | on | Off: the audience sees only the player and timer |
| Players who reach the final | 3 | 2–4, and less than round 1's advance count |
| **Round 3** — turns per player | 9 | |
| Grid size | 6 | 6×6 |
| Time per question (s) | 30 | 0 = no timer |
| Line length | 5 | Cells in a row for the bonus; can't exceed the grid size |
| Line bonus | 5 | Awarded once per game |
| **Tie-break** — time limit (s) | 15 | |

Buttons: **Demo game preset** (6 round 1 questions, 4 qualifiers, one circle of 4 topics with 20 s
turns, 3 final turns each — the full flow in about 15 minutes) and **Restore defaults**.

If fewer players join than a round's advance count, that elimination is skipped (everyone goes
through) and the admin sees a warning.

**Host PIN:** change it under Settings → Host PIN (4–12 digits). Changing it signs out every other
admin session.

## Fixed rules (not settings)

- Round 1 and tie-break: +1 per correct answer.
- Final grid rows: two 1-point, two 2-point and two 3-point cells.
- Tie-break: after 5 unresolved questions, the fastest correct answer decides.
- Round 2: 5 seconds to judge the answer in flight when time runs out.
- Final: scoreboard after every 3 turns per player.

These live in `packages/shared/src/constants.ts`.
