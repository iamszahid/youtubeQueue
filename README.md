# Song Queue

A shared YouTube playlist for parties. A host creates a party and plays music from one screen. Guests scan a QR code (or enter a 6-letter code) and request songs from their phones by pasting YouTube links. Any number of parties can run at the same time, each with its own queue.

## How it works

| Who       | Page             | What they do                                                                                       |
| --------- | ---------------- | -------------------------------------------------------------------------------------------------- |
| Anyone    | `/`              | Create a party, or join one with a code.                                                           |
| Guests    | `/p/CODE`        | Paste a YouTube link (and optionally their name). See what's playing and what's next, live.        |
| Host      | `/p/CODE/player` | On the one controlling device: play the queue, skip or remove songs, pause requests, end the party. |
| Everyone else | `/p/CODE/player` | **Listen along**: a view-only player that follows the party's song and position.            |

- **No accounts.** Creating a party gives the browser a secret **host key**. The host link (`/p/CODE/player#key=…`) carries it, so the host can move the player to another device such as a TV. Keep the host link private.
- **Only one device controls the party.** A host device takes control when it presses **Start the music**, if no other device has it. Merely opening the page doesn't take control, so a phone with the player open can't take over from the TV that's playing. Every control action is checked on the server against that exact device, so a second device can't skip anything, even with the host link. Other devices are view-only.
  - **Handing over:** click **Release control** on the controlling device, then **Start the music** (or **Take control here**) on the other one.
  - **If the controlling device disconnects:** it keeps control for 20 seconds so a reload or Wi-Fi blip doesn't lose it. After that, another host device can take over. After a server restart, the device that had control takes it back automatically.
- **Host links are checked.** Opening a host link whose key differs from the one this browser already has only replaces it once the server confirms the new key, so a fake host link can't lock the host out.
- **Listening along:** listeners stay within about 2.5 seconds of the controlling device, and pause and resume with it. Each listener streams the video on their own device, which uses their data. YouTube's own buttons on a listener's screen (pause, volume) only affect that device.
- **Parties expire.** A party and its songs are deleted after 7 days without activity. **End party** deletes them immediately.
- **Some videos refuse to play outside YouTube.** Labels often block embedding on official music videos. The player skips them automatically. Lyric videos and "audio" uploads usually work.
- **Video quality is chosen by YouTube** from the player's size and the connection. Websites can't set it. To pin a quality such as 720p, click the gear icon in the player once and choose Quality → 720p. YouTube remembers that on the device. Choose Auto to undo it.

## Stack

MongoDB + Mongoose, Express 5 + Socket.IO, React 19 + Vite, and the YouTube IFrame Player API plus oEmbed (no API key needed).

## Local development

Requires Node 22.15+ and MongoDB 6.0+.

```bash
nvm use                               # Node 22, from .nvmrc
npm install
cp server/.env.example server/.env    # optional
npm run dev
```

Open <http://localhost:5180>. The API runs on port 4000, and Vite proxies `/api` and `/socket.io` to it. To test with phones on the same Wi-Fi, open the app at the **Network** address Vite prints (for example `http://192.168.1.2:5180`), so the QR code points somewhere phones can reach.

## Tests

```bash
npm test
```

This runs both test suites. To run one, use `npm test -w server` or `npm test -w client`.

**Server** (`node --test`): unit tests for link parsing, YouTube lookups, party codes and host keys. Plus integration tests that run the real app against a temporary MongoDB database, dropped afterwards, covering:
- creating, joining and ending parties
- host-only actions and the one-controlling-device rule (including reconnects and handovers)
- listen-along sync
- isolation between parties
- overlapping requests (duplicate songs, pausing mid-request, ending mid-request)
- every rate limit
- error handling and security headers

YouTube lookups are stubbed, so no internet is needed. MongoDB must be running locally, or set `TEST_MONGODB_URI` to a database that can be dropped.

**Client** (Vitest + Testing Library in jsdom): the pages, components, live-connection hook, API calls and host-link handling. Sockets and YouTube's player are replaced with fakes, so the tests check exactly what the player is told to do: load, cue, pause, seek, report its position, and retry.

## Configuration

Environment variables, read from `server/.env` locally:

| Variable      | Default                                     | Notes                                                                                     |
| ------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `PORT`        | `4000`                                      | Hosting platforms usually set this for you.                                               |
| `MONGODB_URI` | `mongodb://127.0.0.1:27017/youtube-queue`   | A MongoDB Atlas connection string works.                                                  |
| `TRUST_PROXY` | off                                         | Set to the **number** of proxies in front of the app (e.g. `1` behind Render, Railway, Fly.io, nginx or Caddy) so rate limits see real visitor IPs. Do **not** use `true` — trusting every hop lets clients forge `X-Forwarded-For` and bypass the limits (the server warns if you do). |

## Deploying

The app is a single Node process that serves both the API and the built React app. It needs MongoDB and should sit behind HTTPS. Copy-to-clipboard and other browser features need a secure connection.

### Option A: a Node host (Render, Railway, etc.) with MongoDB Atlas

1. Create a free MongoDB Atlas cluster and copy its connection string. Under Network Access, allow your host's IPs, or `0.0.0.0/0`.
2. Push this project to GitHub and create a web service from it:
   - **Build command:** `npm ci --include=dev && npm run build` (the client build needs dev dependencies)
   - **Start command:** `npm start`
   - **Health check path:** `/api/health`
   - **Environment:** `MONGODB_URI=<your Atlas string>`, `TRUST_PROXY=1`, and `NODE_VERSION=22` if the platform doesn't read `.nvmrc`
3. Free tiers often sleep when idle, so the first visit can take a while. For a live event, use an always-on instance.

### Option B: Docker on your own server

```bash
docker compose up -d --build
```

This runs the app and MongoDB, with data kept in a Docker volume. The app listens on port 4000, on this machine only (`127.0.0.1`). If the port were public, people could skip your proxy and fake the `X-Forwarded-For` header to dodge the rate limits. Put a reverse proxy with HTTPS in front of it, for example with Caddy:

```
party.example.com {
    reverse_proxy localhost:4000
}
```

The image runs as a non-root user, includes a health check, and shuts down cleanly on `docker stop`. To use the image with a managed database instead, run it on its own: `docker build -t song-queue .`, then `docker run -p 4000:4000 -e MONGODB_URI=… -e TRUST_PROXY=1 song-queue`.

**Running Docker on a network that inspects HTTPS** (common on work laptops): the container won't trust the network's certificate, so YouTube lookups fail with "Couldn't reach YouTube". Mount your trusted certificates and set `NODE_EXTRA_CA_CERTS` to that file. This doesn't apply on normal servers.

### Production behaviour

- **Security headers:** applied with Helmet. The Content-Security-Policy only allows YouTube's player and thumbnails. The referrer policy is set so YouTube embeds keep working.
- **Rate limits:** set generously, because everyone at a venue often shares one IP address. They are defined in `DEFAULT_LIMITS` in `server/src/config.js`:
  - 20 new parties per hour (per IP)
  - 30 song requests per minute (per IP)
  - 60 song requests per minute (per party) — so one guest can't fill the whole queue alone
  - 300 API calls per minute (per IP)
  - 120 new live connections per minute (per IP), and at most 25 held open at once (per IP), with one live socket per connection
  - "Per IP" means per IPv4 address, or per IPv6 /56 network, since one home connection owns billions of IPv6 addresses
  - 20 events in a burst, then 5 per second, from each live connection
- **Request limits:** HTTP bodies are capped at 10 KB and live-socket messages at 16 KB; each party's queue is capped at 300 songs; oEmbed titles/channels are length-capped before they're stored.
- **Abuse recovery:** the host can clear the whole queue in one action (`DELETE /api/parties/:code/songs`) to recover from a flood, instead of removing songs one by one.
- **Duplicates:** a video can only be queued once per party. A unique database index enforces this, even when two guests request the same song at the same moment.
- **Live-update flooding:** each live connection's events are rate limited (a token bucket), so nobody, even with the host key, can make the server broadcast to the room in a tight loop. Playback relays are also throttled to two per second per socket; a report inside that window is sent at the end of it rather than dropped, so a pause or resume always reaches listeners.
- **State broadcasts are coalesced:** while one party's state is being sent, further changes share a single follow-up broadcast. A burst of song requests (everyone at a party starting at once) costs a couple of database reads and payloads per guest, not one per request.
- **Error messages:** database and other internal errors are never sent to browsers, which get a generic message. Messages meant for users (for example "Couldn't reach YouTube") are passed on.
- **Caching and compression:** built assets are cached for a year (their file names change on every build). HTML is never cached, API responses are `no-store` (they can carry the host key), and responses are gzip-compressed.
- **Repeat lookups:** successful oEmbed results are cached in memory for 10 minutes (bounded to 500 entries, least recently used dropped first), so a song that's popular across parties, or re-requested after it played, doesn't hit YouTube again. Lookups of the same video at the same moment share one request.
- **HTTP timeouts:** clients get 15s to send headers and 30s for a whole request, enforced every 5s, so slow-client (slowloris) attacks are dropped. Keep-alive connections stay open 65s, longer than a typical proxy's idle timeout, so the app plays nicely behind a reverse proxy (no sporadic 502s).
- **Smaller download for guests:** the player page (with the YouTube player and QR code library) is loaded on demand, so guests' phones don't download it.
- **Database indexes** are synced to the schemas on startup. If existing data conflicts with a new unique index, the server logs it and keeps running.
- **Single instance.** Live updates, rate limits, and which device controls each party are kept in memory. To run more than one instance, add the Socket.IO Redis adapter, a shared store for `express-rate-limit`, and move the control sessions in `server/src/control.js` to Redis.

## API

Host-only endpoints need `Authorization: Bearer <hostKey>` **and** `X-Device-Id: <id>` from the device that currently controls the player.

| Method | Path                               | Host | Body                        | Notes                                                    |
| ------ | ---------------------------------- | ---- | --------------------------- | -------------------------------------------------------- |
| GET    | `/api/health`                      |      |                             | 200 when the database is connected, otherwise 503.        |
| POST   | `/api/parties`                     |      | `{ name? }`                 | Returns `{ code, name, requestsOpen, hostKey }`.          |
| GET    | `/api/parties/:code`               |      |                             | `{ code, name, requestsOpen }`                           |
| GET    | `/api/parties/:code/host`          | key  |                             | 204 if the `Authorization` host key is right, else 403. Used to check host links. |
| PATCH  | `/api/parties/:code`               | ✓    | `{ name?, requestsOpen? }`  | Rename, or pause/resume requests.                        |
| DELETE | `/api/parties/:code`               | ✓    |                             | Ends the party and deletes its songs.                    |
| POST   | `/api/parties/:code/songs`         |      | `{ url, requestedBy? }`     | 400 bad link, 403 paused, 404 missing video, 409 duplicate, 422 not embeddable, 429 queue full |
| POST   | `/api/parties/:code/player/next`   | ✓    | `{ currentId, skipped? }`   | Finish the current song and start the next one.         |
| DELETE | `/api/parties/:code/songs`         | ✓    |                             | Clear the whole queue (keeps the song playing).          |
| DELETE | `/api/parties/:code/songs/:id`     | ✓    |                             | Remove a queued song.                                    |

Live updates: connect with Socket.IO using `auth: { party: CODE }`. The host's player also sends `hostKey` and `deviceId`.

| Direction        | Event             | Payload                                    | Notes                                                                 |
| ---------------- | ----------------- | ------------------------------------------ | --------------------------------------------------------------------- |
| server → client  | `state`           | `{ party, nowPlaying, upNext }`            | On connect and after every change.                                    |
| server → client  | `control`         | `{ hasController, controllerSocketId }`    | Whether a device controls the party, and which socket.                |
| server → client  | `playback`        | `{ songId, position, playing }`            | The controlling device's position, adjusted to the moment it's sent.  |
| server → client  | `ended`           |                                            | The host ended the party.                                             |
| client → server  | `control:claim`   | ack `{ ok, error? }`                       | Host only. Works when no device controls the party, or after a reconnect. |
| client → server  | `control:release` |                                            | From the controlling device.                                          |
| client → server  | `playback`        | `{ songId, position, playing }`            | Only accepted from the controlling device.                            |

## Security

Nothing is "hack proof", but the app has been reviewed and actively attacked, and holds up against the realistic threats for a party app (an abusive guest, a leaked host link, a script hitting the API). What was checked and verified:

- **Injection:** party codes, video links, names and socket handshake fields are all string-coerced and validated (regex / `typeof` guards), so NoSQL operator injection, prototype pollution and type-confusion payloads are inert. Object IDs are validated before any lookup.
- **Auth & control:** the host key is 192-bit random, stored only as a SHA-256 hash, and compared in constant time. Control actions need the host key **and** the controlling device's id; a leaked host link alone, a forged socket id, or a key from another party all fail. The hash is never serialized.
- **XSS/CSRF/clickjacking:** all dynamic text renders through JSX (escaped); the CSP has no `unsafe-inline`/`unsafe-eval` for scripts, restricts frames to YouTube, and `frame-ancestors`/X-Frame-Options block framing. No cookies, so there's no CSRF surface.
- **Resource abuse:** per-IP and per-party rate limits, a per-IP cap on concurrent live connections (taken before the handshake's database lookup, so simultaneous connections can't race past it; IPv6 counted per /56), one live socket per connection, per-connection event rate limits, a 16 KB socket-message cap, throttled and coalesced broadcasts, and a host "clear queue" action bound how much work a cheap request can cause.
- **Info leaks & transport:** internal errors return a generic message (details only logged); API responses are `no-store`; outbound requests go only to a fixed YouTube URL with a validated id and an 8s timeout; HTTP timeouts drop slow-client attacks.

These are exercised by an automated attack suite (30 live attacks: injection, auth/control bypass, header-spoofed rate-limit evasion, oversized/malformed payloads, path traversal, socket flooding, error leaks) plus the 91 server and 108 client tests. The server tests include regression tests for connection-cap races, many sockets on one connection, IPv6 address rotation, and control-event floods.

**Known limits (by design):** single instance, so limits and control state are in memory; no user accounts (the host link is the credential — keep it private); and a volumetric network-level DDoS needs upstream infrastructure (a CDN/proxy), not app code. Always run behind an HTTPS reverse proxy with `TRUST_PROXY` set to the proxy count.

## Notes

- **Corporate networks:** the server scripts use `--use-system-ca` so Node trusts the operating system's certificates. Without it, server-side requests to YouTube fail on networks that inspect HTTPS (for example Zscaler).
