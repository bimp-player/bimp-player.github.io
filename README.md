# bimp-player

Hardened, full-bleed static media player wrapper hosted on GitHub Pages (`https://bimp-player.github.io/`) for the **BIMP** s&box media player.

## Security Model
- Strict `<meta http-equiv="Content-Security-Policy">` allowlisting only approved embed/media origins.
- `strict-origin-when-cross-origin` referrer policy for YouTube embed compatibility.
- Zero `innerHTML` usage; all DOM elements are created via `document.createElement` and `textContent`.
- Strict allowlist validation on every provider parameter before mounting an `<iframe>` or `<video>`.

## Query Contract

| Provider | Query Parameters | Validation |
| --- | --- | --- |
| YouTube | `?p=yt&id=<11-char-id>&t=<0..86400>` | `id`: `^[A-Za-z0-9_-]{11}$`; optional `t`: `0..86400` |
| Twitch Channel | `?p=twitch&kind=ch&id=<channel>` | `id`: `^[A-Za-z0-9_]{1,40}$` |
| Twitch VOD | `?p=twitch&kind=vod&id=<videoId>` | `id`: `^[0-9]{1,20}$` |
| Twitch Clip | `?p=twitch&kind=clip&id=<slug>` | `id`: `^[A-Za-z0-9_-]{1,120}$` |
| Vimeo | `?p=vimeo&id=<videoId>` | `id`: `^[0-9]{1,20}$` |
| SoundCloud | `?p=sc&url=<encoded-https-url>` | `https:`, no credentials, default port, `(www.|m.)?soundcloud.com` |
| VRCDN | `?p=vrcdn&url=<encoded-https-url>` | `https:`, no credentials, default port, `^([a-z0-9-]+\.)*vrcdn\.(live\|cloud)$` (`.ts`/`.flv` via `mpegts.js`, `.m3u8`/`.m3u` via `hls.js`) |
| Custom Stream | `?p=hls&url=<encoded-https-or-wss-url>` | `https:` (`.m3u8`, `.m3u`, `.ts`, `.flv`, `.mp4`, `.webm`, `.mp3`, `.ogg`, `.wav`) or `wss:` (`.flv`, `.ts`); no credentials, default port, public DNS hostname (blocks IP literals, `localhost`, `.local`, `.internal`, `.arpa`) |
| Bandcamp | `?p=bc&url=<encoded-https-url>` | `https:`, no credentials, default port, `^([a-z0-9-]+\.)*bandcamp\.com$` |

## Live Hash Controls (Zero Page Reload)

Append or update the URL hash fragment `#v=80&m=0&p=0&s=42&seq=3&loop=0` to control playback live via `hashchange` without reloading the page:

- `v`: volume `0..100` (default `100`)
- `m`: muted `0` or `1` (default `0`)
- `p`: paused `0` or `1` (default `0`)
- `s`: seek target seconds `0..86400`
- `seq`: monotonically increasing seek sequence integer (seeks only when `seq` changes)
- `loop`: `0` or `1` (default `0`)
- `q`: target resolution height `0..4320` (default `0` = Auto; supported on YouTube, Vimeo, and VRCDN HLS)
- `e`: live expected lobby elapsed time in seconds `0..86400` (default `0`; automatic post-ad & late-joiner drift resync on YouTube and VRCDN VOD)
- `c`: captions `0` or `1` (default `0`; supported on YouTube, Vimeo, and VRCDN/HLS `<video>`)

Supported live control targets: YouTube (`enablejsapi=1` `postMessage`), Vimeo (`postMessage`), SoundCloud (`postMessage`), and VRCDN (native HTML5 `<video>`).

## Zero-Reload `keypress` Command Receiver

For embedded surfaces where updating the URL reloads the page, send printable ASCII frames `~k=val;` via `keypress` (`WebPanel.OnKeyTyped(char)`):

- `~v=0..100;` — volume
- `~m=0|1;` — mute
- `~p=0|1;` — pause/play
- `~s=0..86400;` — absolute seek
- `~d=-3600..3600;` — relative seek delta (e.g. `~d=-10;`, `~d=+10;`)
- `~l=0|1;` — loop
- `~q=0..4320;` — target resolution height (`0` = Auto)
- `~e=0..86400;` — live lobby elapsed time for drift resync
- `~c=0|1;` — captions toggle

