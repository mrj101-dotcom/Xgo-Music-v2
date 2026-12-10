# Garland Music v2 — Your Spotify Library

**Version: 1.0.0** • **Price: US$19 one-off** • **By Joel Garland — Garland AI**

## What it is

A Spotify-style music player that plays **your real Spotify library** — not made-up tracks, not demo tones.

Open `player.html` in a browser, connect your own Spotify account, and it shows and plays your real:

- **Tracks** — Liked Songs and any track you search for
- **Albums** — your saved albums
- **Artists** — artists you follow
- **Playlists** — your playlists, including Late Night House
- **Podcasts** — shows you follow
- **Episodes** — your saved episodes
- **Audiobooks** — search Spotify's audiobook catalogue (there is no saved-audiobooks list in the Spotify Web API, so audiobooks are found by search)
- **Shows** — podcast shows

With real cover art, real titles, real creators, and real playback on your active Spotify device.

## Spotify-style layout

Dark background, left sidebar (Home, Search, Your Library), main content with playlists / albums / artists / podcasts, and a bottom player bar with play / pause, next / previous, progress / seek, volume, shuffle, repeat, queue, like, and device picker. Garland Music name with Aussie green / gold accents. It is not Spotify, and uses no Spotify logo or trademark.

## How to use — 5 minutes

1. **Spotify app (free):** go to developer.spotify.com/dashboard, create an app, copy its Client ID, and add this page's URL as a Redirect URI.
2. **Open `player.html`** in a browser.
3. **Connect / Settings → paste your Client ID → Connect with Spotify** and sign in. Or paste a short-lived access token from the Spotify Web API Console for testing.
4. **Open Spotify on your phone first** (for Joel: Galaxy A17 5G, SM-A176B) so there is an active device, then pick it in the device picker.
5. Browse Home, Search (all types), or Your Library (filter by Playlists / Tracks / Albums / Artists / Podcasts / Episodes / Audiobooks / Shows), and press Play.

Until you connect, the player shows a clearly labelled snapshot of Joel's real Spotify library from 10 Dec 2026 (account Moelzy101) — Late Night House, DJ, Melodic Techno 2026 TOP 30, Headroom Selects, ADHD Dopamine House Music, Moelzy101, Liked Songs, Your Episodes, 3 saved albums, 6 top artists, The Human Experience Podcast. Live data replaces the snapshot on connect.

## What is real

- Real Spotify catalogue, real cover art, real search results — via the Spotify Web API (`https://api.spotify.com/v1`).
- Real playback — play, pause, next, previous, seek, volume, shuffle, repeat, queue, like — sent to Spotify, played on your active Spotify device.
- Real library — playlists, tracks, albums, artists, podcasts, episodes, shows, fetched live from your account.

## Honest limits

- This player is a **front end for Spotify**. It does not include any music, podcast, episode or audiobook files, it does not download audio, and it does not copy any copyrighted audio.
- You need your own Spotify account. Full playback needs **Spotify Premium** and an **active Spotify device** — open Spotify on your phone or computer first. Without an active device, Spotify will not start playback.
- It needs your own Spotify app Client ID (free). Your token is stored only in your browser's local storage; no token or key is included in this product.
- Audiobooks: the Spotify Web API has no "saved audiobooks" list endpoint, so saved audiobooks cannot be listed — search for them instead.
- Garland Music is not Spotify, is not affiliated with or endorsed by Spotify, and does not replace Spotify. It does not beat Spotify on catalogue, scale or streaming quality — it plays Spotify's catalogue, through Spotify.
- No sales, income or results are guaranteed.

## Settings, help, privacy & offline mode

- **Settings:** Connect / Settings in the app, or `config.example.json`. Change the Client ID and defaults there — no code editing needed for everyday changes.
- **Help:** this README, plus the in-app Connect / Settings screen.
- **Privacy:** see `PRIVACY.md`. Your Spotify token stays in your browser only. Nothing is sent anywhere except to Spotify's own API when you use it.
- **Offline mode:** the player layout loads offline, but music, search and library need an internet connection to Spotify. There is no offline music in this product.

## Files

- `player.html` — the whole player, single file
- `README.md` — this file
- `config.example.json` — Spotify Client ID / redirect placeholders, empty, no real keys
- `PRIVACY.md` — privacy notes
- `GEMINI.md` — Gemini API notes (optional, for a future assistant feature)

## Future-proofing

- HTML with no external requests except the Spotify Web API (`api.spotify.com`, `accounts.spotify.com`) and Spotify cover-art images returned by that API.
- Version in this README and in `player.html`.
- No deprecated APIs. Spotify API changes are Spotify's — check the Spotify Web API docs if a call changes.
