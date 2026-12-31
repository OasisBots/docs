# Oasis Download

Send a link to [@OasisDownloadBot](https://t.me/OasisDownloadBot), pick a format, get the file.

[العربية](README.ar.md) · [Usage](#usage) · [Groups](#groups) · [Sources](#sources) · [Commands](#commands) · [Limits](#limits) · [Invites](#invites) · [Proxy](#proxy) · [Errors](#errors) · [Data](#data)

## Usage

```text
https://vimeo.com/22439234
```

The bot replies with the available formats:

| Input | Output |
|---|---|
| Video | MP4 in the listed qualities, MP3, M4A, SRT subtitles |
| Folder or playlist | Browse and pick; cloud folders also as one ZIP |
| Document or slides | PDF |
| Direct file URL | The file, unchanged |

Up to 10 links per message. To skip the format step, turn on auto-download in `/settings`.

## Groups

Add [@OasisDownloadBot](https://t.me/OasisDownloadBot) to a group.

| Send | Get |
|---|---|
| `/get <link>` | Video or file |
| `/mp3 <link>` | Audio only |
| `/get` or `/mp3` as a reply to a message with a link | The same |

- Video comes in up to 720p. For other qualities use the private chat.
- The bot does not read other messages.
- Limits are those of the person who asks. Only that person can cancel.
- Folders, playlists and torrents: private chat only.

## Sources

| Type | Sites |
|---|---|
| Video | YouTube, Vimeo, Dailymotion, Twitch, Kick, Rumble, Streamable, TED, OK.ru |
| Social | TikTok, Instagram, Facebook, X, Reddit, VK, Snapchat, Pinterest, Bluesky, LinkedIn, Weibo, Imgur, Flickr |
| Audio | SoundCloud, Mixcloud |
| Cloud | Google Drive, OneDrive, MEGA, MediaFire, Dropbox, Pixeldrain |
| Documents | SlideShare, SlideServe, Issuu, AnyFlip, FlipHTML5, Calameo |
| Other | Archive.org, any public direct link |

Sites are tested regularly and switched off while broken. `/sites` shows the live list.

Not supported: live streams, DRM, private or paid content.

## Commands

| Command | Action |
|---|---|
| `/search <words>` | Search videos and music |
| `/files` | Resend earlier files without a new download |
| `/cancel` | Stop all your jobs |
| `/settings` | Auto-download, iPhone-compatible video, captions |
| `/proxy` | Set or remove your proxy |
| `/plan` | Usage, limits, prices |
| `/invite` | Your invite link and points |
| `/language` | 30 languages |
| `/report` | Send a problem to an admin |
| `/paysupport` | Payment problems and refunds |
| `/privacy` | What is stored |
| `/delete_me` | Delete your data |

## Limits

| | Free | Subscriber |
|---|--:|--:|
| Traffic per 7 days | 3 GB | 50 GB |
| Parallel jobs | 1 | 3 |
| Queued jobs | 10 | 20 |
| Documents per day | 10 | 100 |
| File size | 2 GB | 2 GB |

2 GB is Telegram's limit for bots. Failed and cancelled jobs do not count as traffic. Limits can change; `/plan` is authoritative.

Payment is in Telegram Stars. The 30-day plan renews automatically until you stop it in `/plan`. Longer plans are paid once.

## Invites

Points are paid for use, not for opened links. `/invite` shows your link and balance.

| Your friend | You get |
|---|--:|
| Receives a first file | 1 |
| Downloads again on another day, within 30 days | 2 |
| Pays for the first time | 1 per 10 ⭐ |

| Points | Premium days |
|--:|--:|
| 10 | 3 |
| 30 | 10 |
| 80 | 30 |

- A new friend starts with 3 points, credited with the first file.
- Each person counts once, also after `/delete_me`.
- At most 90 points from friends' files in 30 days. Purchases are not capped.
- A refunded purchase takes its points back.

## Proxy

Optional. Used only after a site has refused the bot's own server.

```text
http://user:password@host:port
socks5://user:password@host:port
host:port:user:password
```

1. Send `/proxy`, then the proxy in one message.
2. The bot tests it, stores it encrypted and deletes your message.
3. Send the link again.

The proxy operator can see which hosts are contacted. Use one you trust.

## Errors

| Message | Cause | Fix |
|---|---|---|
| `refuses our server` | The site blocks the bot's IP | Tap **Try again by itself** (hourly, 24 h) or set a [proxy](#proxy) |
| `was not found` | Deleted, private or wrong link | Open the link in a private browser window |
| `paid or locked` | DRM, login or paywall | Not possible |
| `too large` | Over 2 GB | Pick a lower quality |
| `downloaded too often today` | Quota of the source, e.g. Google Drive | Try again the next day |
| `Share links from the Reddit app` | Short `/s/` link | Open it in a browser and send the `/comments/` URL |
| `under maintenance` | The site failed its tests | Try later |
| `failed on our side. Code: …` | Internal error | Send the code with `/report` |

## Data

- **Stored:** Telegram ID, name, language, settings, links, button presses, file history. Files are cached without your name.
- **Deleted by `/delete_me`:** all of the above except cached files. An active subscription is lost.
- **Kept:** payment records (needed for refunds), 7-day traffic counter, encrypted backups made earlier, your bare ID (so an invitation counts once).
- **Scanning:** every file is checked for malware before delivery. Harmful files are blocked.

## Legal

Download only what you have the right to use. Copyright complaints: `/contacts`, with the original URL and proof of ownership. Confirmed files are removed and the link is blocked.

Not affiliated with Telegram or any listed site.
