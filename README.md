# Juke

Turn a Spotify playlist into a deck of printable music cards. One side of each card has a QR code, the other side has the song title, artist and release year. Scan a card with Juke to play the song, guess the year, flip the card to check.

Live: https://theartcher.github.io/juke/

## How it works

1. **Create**: paste a Spotify playlist link and log in to Spotify. Juke reads the songs in the playlist.
2. **Check**: swipe through the cards. Swipe right if the title, artist and year are correct, left if not.
3. **Repair**: fix or remove the cards you marked as wrong.
4. **Print**: Juke generates a PDF with six 65 mm cards per A4 sheet, fronts and backs on alternating pages. Pick whether your printer flips on the long or short edge so the backs line up.
5. **Scan**: point the camera at a card and Juke plays the song through Spotify.

Playback requires Spotify Premium.

Playlists made by Spotify (mixes, Daily Mix, *Your Top Songs*) don't work: the Spotify API doesn't return their songs. Copy the songs into a playlist of your own first.

## Project layout

```
app/juke/            Flutter app (web and Android)
  lib/pages/         One file per screen
  lib/stores/        App state (provider)
  lib/utility/       Spotify API, PDF generation
  web/               index.html and the Spotify login callback page
.github/workflows/   GitHub Pages deployment
```

## Running locally

Requires Flutter (stable) and a Spotify app from the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).

Create `app/juke/assets/.env`:

```env
CLIENT_ID=<your Spotify client ID>
ANDROID_REDIRECT_URL=spotify-sdk://auth
WEB_REDIRECT_URL=http://127.0.0.1:8080/spotify-auth-callback.html
```

Add both redirect URLs to your Spotify app's Redirect URIs. Then:

```sh
cd app/juke
flutter pub get
flutter run -d chrome --web-port 8080
```

The `.env` file is bundled into the app, so it must not contain secrets. Juke only needs the client ID.

## Deployment

Every push to `main` that changes `app/juke/` builds the web app and deploys it to GitHub Pages (`.github/workflows/deploy-github-pages.yml`). The app is built with `--base-href "/juke/"` to match the Pages URL.

The workflow writes `assets/.env` from these repository secrets:

| Secret | Value |
|---|---|
| `SPOTIFY_CLIENT_ID` | Spotify client ID |
| `SPOTIFY_ANDROID_REDIRECT_URL` | `spotify-sdk://auth` |
| `SPOTIFY_WEB_REDIRECT_URL` | `https://theartcher.github.io/juke/spotify-auth-callback.html` |

The web redirect URL must also be listed in the Spotify Developer Dashboard. To redeploy without a code change, run the workflow manually from the Actions tab.
