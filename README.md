# 🎬 Quote Auto Poster

> Fully automated TikTok video generator — picks curated Burmese quotes, renders them with perfect Myanmar typography on cinematic stock footage, and posts daily via Buffer. **100% free, zero maintenance.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![TikTok](https://img.shields.io/badge/TikTok-@mr.cheese202-black?logo=tiktok)](https://www.tiktok.com/@mr.cheese202)

## How It Works

```
quotes/*.json → random pick → HarfBuzz text overlay via Chrome → FFmpeg render on stock video → CDN upload → Buffer API → TikTok
```

One script. One cron job. Daily Burmese motivational content — forever.

## Pipeline Steps

| Step | What happens |
|------|-------------|
| 1. **Quote selection** | Picks the least-used quote from the SQLite database (200+ curated Burmese quotes across 4 categories, no repeats until all used) |
| 2. **Font detection** | Uses local Burmese fonts (`fonts/font.ttf`, `fonts/Z09LatYaySat-Regular.ttf`) or downloads Montserrat as fallback |
| 3. **Background video** | Downloads a free vertical clip from Mixkit CDN (no API key needed), or searches Pexels for Myanmar-themed footage (if key provided) |
| 4. **Background music** | Selects a random track from the matching category folder (`music/romance/`, `music/sad/`, etc.) |
| 5. **Text rendering** | Renders Burmese text via headless Chrome + HarfBuzz (100% accurate Myanmar Unicode shaping) with FFmpeg drawtext as fallback |
| 6. **FFmpeg render** | Overlays auto-scaling captions on 1080×1920 video with background music mixing |
| 7. **CDN upload** | Hosts via GitHub Releases (public repos) → Catbox → Tmpfiles → Litterbox |
| 8. **Buffer post** | Schedules the video on your connected TikTok account via Buffer GraphQL API (REST fallback) |

## Live Demo

📺 **TikTok:** [@mr.cheese202](https://www.tiktok.com/@mr.cheese202)

- Daily posts via GitHub Actions → Buffer API → TikTok
- 200+ curated Burmese quotes across romance, sad, motivate, and neutral categories

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/Jolly30/Quote-Auto-Poster.git
cd Quote-Auto-Poster

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set your Buffer token
export BUFFER_ACCESS_TOKEN="your-buffer-token"

# 4. Run the pipeline
python video_generator.py
```

> **Note:** FFmpeg must be installed and available in your PATH. On macOS: `brew install ffmpeg`. On Ubuntu: `sudo apt install ffmpeg`.

## Environment Variables

| Variable | Required | Default | Description |
|----------|:--------:|---------|-------------|
| `BUFFER_ACCESS_TOKEN` | ✅ | — | Buffer API token for TikTok posting |
| `PEXELS_API_KEY` | ❌ | — | Custom video search (uses free Mixkit if absent) |
| `VIDEO_DURATION` | ❌ | `10.0` | Fixed video duration in seconds (uses full audio length if not set) |
| `MUSIC_VOLUME` | ❌ | `0.8` | Background music volume (0.0–1.0) |
| `FONT_SIZE` | ❌ | `58` | Caption font size (auto-scales for long quotes) |
| `FONT_COLOR` | ❌ | `0xFFDE59` | Caption font color (warm golden yellow) |
| `TEXT_WRAP_WIDTH` | ❌ | `25` | Characters per line before wrapping |

## Quote Categories

The project ships with 200+ curated Burmese quotes organized into 4 categories:

| Category | File | Quotes | Music Folder | Hashtags |
|----------|------|--------|--------------|----------|
| **Romance** | `quotes/romance.json` | 50 | `music/romance/` | `#အချစ် #crush #lovequotes #romance` |
| **Sad** | `quotes/sad.json` | 50 | `music/sad/` | `#sad #ဝမ်းနည်းခြင်း #brokenheart #lonely` |
| **Motivate** | `quotes/motivate.json` | 50 | `music/motivate/` | `#motivation #ခွန်အား #အောင်မြင်မှု #success` |
| **Neutral** | `quotes/neutral.json` | 50 | `music/neutral/` | `#peaceful #အေးချမ်းမှု #chill #life` |

Each category automatically selects matching background music and generates category-specific TikTok hashtags.

### Adding Quotes

Edit the appropriate JSON file in `quotes/`:

```json
[
  {
    "quote": "မင်းရဲ့ အသံလေးကို ကြားလိုက်ရရုံနဲ့...",
    "author": "Author Name"
  }
]
```

Then rebuild the database:

```bash
python setup_db.py
```

## Typography & Fonts

This project is built specifically for **Burmese (Myanmar) text** with proper Unicode rendering:

- **Primary:** Headless Chrome + HarfBuzz — 100% accurate Myanmar Unicode shaping (vowels, medials, consonant stacks)
- **Fallback:** FFmpeg `drawtext` filter with custom font file
- **Local fonts:** `fonts/font.ttf`, `fonts/Z09LatYaySat-Regular.ttf` (YoeYar-One)
- **Auto-download:** Montserrat Bold as last resort if no local font is found

Text auto-scales based on quote length to prevent crowding on mobile screens.

## Video Sources

### Free (No API Key) — Mixkit CDN

8 curated vertical nature clips (starry skies, rain, rivers, mountains, sunsets). Zero registration, zero download limits.

### Optional — Pexels API

If `PEXELS_API_KEY` is set, the pipeline searches Pexels with Myanmar-themed terms:
- Bagan pagoda sunrise, Inle lake fishermen, Buddhist temple candles
- Mandalay bridge sunset, Southeast Asia misty mountains
- Ancient temple ruins, tropical rainforest waterfalls

### Local Videos

Drop `.mp4`/`.mov`/`.m4v`/`.webm` files into `videos/` (or `videos/<category>/`) to use your own footage.

## CDN Upload Fallback Chain

| Priority | Service | Notes |
|----------|---------|-------|
| 1st | **GitHub Releases** | Public repos only, permanent URL |
| 2nd | **Catbox.moe** | Free, permanent public CDN |
| 3rd | **Tmpfiles.org** | Free, 48-hour expiration |
| 4th | **Litterbox** | Free, 24-hour expiration |

Private repos still archive videos on GitHub Releases as backup.

## Buffer API Integration

The pipeline tries **two Buffer APIs** in order:

1. **GraphQL API** (`api.buffer.com`) — Modern API, mandatory for new Buffer accounts (2026+)
2. **Legacy REST API** (`api.bufferapp.com`) — Fallback for older developer accounts

Both APIs automatically detect your connected TikTok channel and schedule the post.

## Database

SQLite database (`quotes.db`) tracks everything:

- **quotes** — 200+ curated Burmese quotes with usage counts and categories
- **post_history** — every post with status, CDN URL, and Buffer post ID
- **analytics** — engagement metrics (views, likes, comments, shares)

```bash
# Setup database from quotes/*.json
python setup_db.py

# Query directly
sqlite3 quotes.db "SELECT quote, author, category FROM quotes WHERE used_count = 0 LIMIT 5"
sqlite3 quotes.db "SELECT * FROM post_history ORDER BY posted_at DESC LIMIT 10"
```

## 24/7 Cloud Hosting (GitHub Actions)

The pipeline runs automatically every day at **9:00 AM Myanmar time** (2:30 AM UTC) via GitHub Actions.

### Setup

1. Create a **GitHub repo** (public or private)
2. Push: `video_generator.py`, `db_utils.py`, `setup_db.py`, `quotes/`, `music/`, `fonts/`, `requirements.txt`, `.github/`
3. Add `BUFFER_ACCESS_TOKEN` to **Repository Secrets**
4. Optionally add `PEXELS_API_KEY` to **Repository Secrets** for Myanmar-themed stock footage
5. Enable the Actions workflow — it runs daily on cron

### Manual Trigger

You can also trigger a run manually from the **Actions** tab → "Run workflow".

## Claude Code Integration

This project includes custom Claude Code tooling:

- **MCP Server** — SQLite connection to `quotes.db` for browsing, querying, and managing quotes
- **Skill** (`quote-auto-poster`) — Manages the quotes database and runs the pipeline via natural language
- **Agent** (`quote-auto-poster`) — Project-aware assistant with full pipeline knowledge for debugging and extending

## Project Structure

```
├── .github/workflows/    # GitHub Actions cron auto-posting workflow
├── .claude/
│   ├── agents/           # Claude Code agent definition
│   └── skills/           # Claude Code skill definition
├── docs/                 # Documentation, presentations, and slides
│   ├── feedback/
│   ├── screenshots/
│   ├── slides/
│   └── pitch.md
├── fonts/                # Custom Burmese fonts (YoeYar-One)
│   ├── font.ttf
│   └── Z09LatYaySat-Regular.ttf
├── music/                # Category-based background music
│   ├── romance/
│   ├── sad/
│   ├── motivate/
│   └── neutral/
├── quotes/               # 200+ curated Burmese quotes (JSON)
│   ├── romance.json
│   ├── sad.json
│   ├── motivate.json
│   └── neutral.json
├── videos/               # Optional local Myanmar video clips
├── video_generator.py    # Main video rendering & posting pipeline
├── setup_db.py           # Database setup & quote loader script
├── db_utils.py           # SQLite database utilities
├── quotes.db             # SQLite database for post tracking & rotation
├── requirements.txt      # Python dependencies
├── .mcp.json             # MCP server configuration
└── LICENSE               # MIT License
```

## Output Specs

| Property | Value |
|----------|-------|
| Resolution | 1080×1920 (vertical, TikTok-native) |
| Text rendering | HarfBuzz via headless Chrome (perfect Burmese Unicode) |
| Captions | Auto-scaling centered golden text with black shadow |
| Music | Category-matched background tracks with fade in/out |
| Encoding | H.264 high profile, AAC 192k audio |

## License

MIT — use it, fork it, automate your own content.
