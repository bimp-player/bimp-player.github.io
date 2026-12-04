# bimp-player

Hardened, full-bleed static media player wrapper hosted on GitHub Pages (`https://claw256.github.io/bimp-player/`) for the **BIMP** s&box media player.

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
| VRCDN | `?p=vrcdn&url=<encoded-https-url>` | `https:`, no credentials, default port, `^([a-z0-9-]+\.)*vrcdn\.(live\|cloud)$` (HLS `.m3u8` via `hls.js`) |
| Bandcamp | `?p=bc&url=<encoded-https-url>` | `https:`, no credentials, default port, `^([a-z0-9-]+\.)*bandcamp\.com$` |
