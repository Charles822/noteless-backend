# Channel Transcript Extraction — Agent Handoff

This document is a self-contained brief for building a **new standalone repo** that fetches YouTube video transcripts for an entire channel in resumable batches. It was derived from the HTFBI / Noteless Django project (this repo).

**Your scope (v1):** channel in → batched video discovery → transcript fetch → JSON storage → batch digest report.

**Out of scope (v1):** vault/tagging UI, LLM summarization (documented as Phase 2).

---

## 1. Project Goal

Build a CLI tool that:

1. Accepts a **YouTube channel** as input (`@handle`, channel URL, or `UC...` channel ID).
2. Discovers videos via the channel's **uploads playlist**, paginated in batches.
3. Fetches **metadata + captions/transcript** for each video.
4. Stores results as **JSON files on disk** (vault-friendly).
5. Supports **resume** across multiple runs via a persisted `pageToken` and idempotent skip logic.
6. Writes a **batch digest** (`.md` report) after each run with counts, failures, and the resume command.

Future work (Phase 2): LLM digest per video, vault with tagging — user will define schema later.

---

## 2. Source Repo Reference (HTFBI / Noteless)

### What the old project does

Single-video pipeline: one YouTube URL → metadata → transcript → optional Groq LLM summary → Django `Note`.

```
YouTube URL → extract_video_id → fetch_video_info → Video model
                                          ↓
                              fetch_video_transcript → Transcript JSONField
                                          ↓
                              get_agent_response (Groq) → Note model
```

### Key source files to copy/adapt

| File | What to take | Action |
|------|--------------|--------|
| `contents/youtube_data.py` | URL parsing, metadata fetch, transcript fetch | Copy + refactor (remove Django ORM) |
| `contents/models.py` | Video + Transcript field schema | Use as JSON schema reference |
| `notes/serializers.py` | Get-or-create / skip-if-exists orchestration | Reimplement as file-based idempotency |
| `ai_agent/llama3_agent.py` | Chunk + LLM digest pipeline | Phase 2 only — reference, do not port in v1 |

### What NOT to port

- Django, DRF, Celery, Redis, MySQL/Postgres
- Auth, payments, notes/lists/interactions apps
- Hardcoded proxy host (`gate.visitxiangtan.com:10001`) — make configurable

### Known bugs in source (fix in new repo)

1. **`validate_transcript_language`** — loop returns on first transcript; manual captions are never correctly preferred over auto-generated.
2. **`fetch_video_transcript`** — tightly coupled to Django `Video.objects`; no error handling for missing captions.
3. **Proxy always on** — no env flag to disable for local dev.
4. **No channel enumeration** — only single-video workflow exists today.

---

## 3. New Repo Scaffold

### Suggested directory layout

```
channel-transcripts/
├── .env.example
├── .gitignore
├── README.md
├── requirements.txt
├── pyproject.toml          # optional
├── channel_transcripts/
│   ├── __init__.py
│   ├── __main__.py           # python -m channel_transcripts
│   ├── cli.py                # argparse entrypoints
│   ├── config.py             # env loading via python-decouple
│   ├── youtube/
│   │   ├── __init__.py
│   │   ├── client.py         # build YouTube API client
│   │   ├── channel.py        # resolve_channel, list_videos
│   │   ├── video.py          # extract_video_id, fetch_video_info
│   │   └── transcript.py     # fetch_transcript, language selection
│   ├── storage/
│   │   ├── __init__.py
│   │   ├── paths.py          # data dir helpers
│   │   ├── state.py          # batch_state.json read/write
│   │   └── writer.py         # metadata.json, transcript.json, status.json
│   ├── batch/
│   │   ├── __init__.py
│   │   ├── runner.py         # main batch loop
│   │   └── digest.py         # batch digest markdown writer
│   └── utils/
│       ├── __init__.py
│       └── retry.py          # sleep/retry for API errors
└── data/                     # gitignored — runtime output
    └── channels/
        └── {channel_id}/
            ├── channel.json
            ├── batch_state.json
            ├── videos/
            │   └── {video_id}/
            │       ├── metadata.json
            │       ├── transcript.json
            │       └── status.json
            └── digests/
                └── batch_{timestamp}.md
```

### `requirements.txt`

```txt
youtube-transcript-api==0.6.2
google-api-python-client==2.137.0
google-auth==2.32.0
python-decouple==3.8
```

Optional (Phase 2):

```txt
groq==0.9.0
```

Python version: **3.12**

### `.env.example`

```env
# Required
YT_API_KEY=your_youtube_data_api_v3_key

# Transcript fetching — enable if YouTube blocks your server IP
USE_PROXY=false
PROXY_HOST=gate.visitxiangtan.com:10001
PROXY_USERNAME=
PROXY_PASSWORD=

# Phase 2 only — LLM digest
GROQ_API_KEY=

# Optional
DATA_DIR=./data
REQUEST_DELAY_SECONDS=0.5
```

### `.gitignore` (minimum)

```
.env
data/
__pycache__/
*.pyc
.venv/
```

---

## 4. Credentials Setup

### Required: `YT_API_KEY`

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select a project.
3. Enable **YouTube Data API v3** (APIs & Services → Library).
4. Create an **API key** (APIs & Services → Credentials → Create Credentials → API key).
5. (Recommended) Restrict the key to YouTube Data API v3 only.

**No OAuth required.** The API key covers channel/video metadata. Transcripts come from `youtube-transcript-api` (scrapes public caption tracks).

**Default quota:** 10,000 units/day.

| API call | Cost |
|----------|------|
| `channels.list` | 1 unit |
| `playlistItems.list` | 1 unit per page (up to 50 items) |
| `videos.list` | 1 unit per call |

For a channel with 500 videos: ~1 (channel) + ~10 (playlist pages) + ~500 (metadata) ≈ **511 units** per full pass (transcript fetch does not consume YouTube API quota).

### Conditional: Proxy (`USE_PROXY`, `PROXY_*`)

The HTFBI production deployment required an HTTP proxy because YouTube blocks transcript requests from datacenter IPs.

- Set `USE_PROXY=true` and fill `PROXY_HOST`, `PROXY_USERNAME`, `PROXY_PASSWORD`.
- Source repo hardcoded host: `gate.visitxiangtan.com:10001` — make this configurable.
- Local dev often works without a proxy (`USE_PROXY=false`).

### Phase 2: `GROQ_API_KEY`

Get from [Groq Console](https://console.groq.com/). Used for per-video LLM summarization (see Section 11).

---

## 5. Core Modules to Implement

### 5.1 `config.py`

```python
from decouple import config

YT_API_KEY = config("YT_API_KEY")
USE_PROXY = config("USE_PROXY", default=False, cast=bool)
PROXY_HOST = config("PROXY_HOST", default="gate.visitxiangtan.com:10001")
PROXY_USERNAME = config("PROXY_USERNAME", default="")
PROXY_PASSWORD = config("PROXY_PASSWORD", default="")
DATA_DIR = config("DATA_DIR", default="./data")
REQUEST_DELAY_SECONDS = config("REQUEST_DELAY_SECONDS", default=0.5, cast=float)
GROQ_API_KEY = config("GROQ_API_KEY", default="")  # Phase 2
```

### 5.2 `youtube/client.py`

```python
import googleapiclient.discovery
from channel_transcripts.config import YT_API_KEY

def build_youtube_client():
    return googleapiclient.discovery.build(
        "youtube", "v3", developerKey=YT_API_KEY
    )
```

### 5.3 `youtube/video.py` — ported from `contents/youtube_data.py`

```python
from urllib.parse import urlparse, parse_qs

def extract_video_id(youtube_url: str) -> str | None:
    """Copy as-is from contents/youtube_data.py."""
    query = urlparse(youtube_url)
    if query.hostname == "youtu.be":
        return query.path[1:]
    if query.hostname in ("www.youtube.com", "youtube.com"):
        if query.path == "/watch":
            p = parse_qs(query.query)
            return p.get("v", [None])[0]
        if query.path.startswith("/embed/"):
            return query.path.split("/")[2]
        if query.path.startswith("/v/"):
            return query.path.split("/")[2]
    return None


def fetch_video_info(youtube, video_id: str) -> dict:
    """
    Returns parsed metadata dict (not raw API response).
    Ported from contents/youtube_data.py fetch_video_info().
    """
    response = youtube.videos().list(
        part="snippet,contentDetails",
        id=video_id,
    ).execute()

    if not response.get("items"):
        raise ValueError(f"No video found for id={video_id}")

    item = response["items"][0]
    snippet = item["snippet"]
    details = item["contentDetails"]

    return {
        "youtube_video_id": video_id,
        "youtube_url": f"https://www.youtube.com/watch?v={video_id}",
        "title": snippet["title"],
        "channel_name": snippet["channelTitle"],
        "channel_id": snippet["channelId"],
        "original_language": snippet.get("defaultAudioLanguage", "na"),
        "duration": details["duration"],           # ISO 8601, e.g. PT1H2M3S
        "tags": snippet.get("tags", []),
        "published_at": snippet["publishedAt"],    # ISO 8601
        "description": snippet.get("description", ""),
    }
```

### 5.4 `youtube/channel.py` — NEW (does not exist in source repo)

```python
import re

def normalize_channel_input(channel: str) -> dict:
    """
    Parse user input into one of: handle, channel_id, or url.
    Accepts: '@handle', 'handle', 'UC...', 'https://www.youtube.com/@handle', etc.
    """
    channel = channel.strip()
    if channel.startswith("http"):
        # Extract @handle or /channel/UC... from URL
        handle_match = re.search(r"youtube\.com/@([^/?]+)", channel)
        if handle_match:
            return {"type": "handle", "value": handle_match.group(1)}
        id_match = re.search(r"youtube\.com/channel/(UC[^/?]+)", channel)
        if id_match:
            return {"type": "channel_id", "value": id_match.group(1)}
        raise ValueError(f"Cannot parse channel URL: {channel}")
    if channel.startswith("@"):
        return {"type": "handle", "value": channel[1:]}
    if channel.startswith("UC") and len(channel) == 24:
        return {"type": "channel_id", "value": channel}
    return {"type": "handle", "value": channel}


def resolve_channel(youtube, channel_input: str) -> dict:
    """
    Resolve channel to metadata + uploads playlist ID.
    Returns:
        {
            "channel_id": "UC...",
            "channel_name": "...",
            "handle": "@..." or null,
            "uploads_playlist_id": "UU...",
            "subscriber_count": int,
            "video_count": int,
        }
    """
    parsed = normalize_channel_input(channel_input)

    if parsed["type"] == "handle":
        request = youtube.channels().list(
            part="contentDetails,snippet,statistics",
            forHandle=parsed["value"],
        )
    else:
        request = youtube.channels().list(
            part="contentDetails,snippet,statistics",
            id=parsed["value"],
        )

    response = request.execute()
    if not response.get("items"):
        raise ValueError(f"Channel not found: {channel_input}")

    item = response["items"][0]
    return {
        "channel_id": item["id"],
        "channel_name": item["snippet"]["title"],
        "handle": item["snippet"].get("customUrl"),
        "uploads_playlist_id": item["contentDetails"]["relatedPlaylists"]["uploads"],
        "subscriber_count": int(item["statistics"].get("subscriberCount", 0)),
        "video_count": int(item["statistics"].get("videoCount", 0)),
    }


def list_playlist_videos(
    youtube,
    playlist_id: str,
    page_token: str | None = None,
    max_results: int = 50,
) -> dict:
    """
    List one page of videos from the uploads playlist.
    Returns:
        {
            "video_ids": ["abc123", ...],
            "next_page_token": "CAUQAA" or None,
            "items": [raw playlist item dicts],
        }
    """
    response = youtube.playlistItems().list(
        part="contentDetails,snippet",
        playlistId=playlist_id,
        maxResults=min(max_results, 50),
        pageToken=page_token,
    ).execute()

    video_ids = [
        item["contentDetails"]["videoId"]
        for item in response.get("items", [])
    ]

    return {
        "video_ids": video_ids,
        "next_page_token": response.get("nextPageToken"),
        "items": response.get("items", []),
    }
```

### 5.5 `youtube/transcript.py` — refactored from `contents/youtube_data.py`

```python
from youtube_transcript_api import YouTubeTranscriptApi
from youtube_transcript_api._errors import (
    TranscriptsDisabled,
    NoTranscriptFound,
    VideoUnavailable,
)
from channel_transcripts.config import USE_PROXY, PROXY_HOST, PROXY_USERNAME, PROXY_PASSWORD


def get_proxies() -> dict | None:
    if not USE_PROXY:
        return None
    return {
        "https": f"https://{PROXY_USERNAME}:{PROXY_PASSWORD}@{PROXY_HOST}"
    }


def select_transcript_language(transcript_list, preferred_language: str) -> str:
    """
    FIXED version — prefer manual captions over auto-generated.
    Replaces broken validate_transcript_language() from source repo.
    """
    manual = []
    generated = []
    for t in transcript_list:
        (generated if t.is_generated else manual).append(t)

    # Normalize preferred language (e.g. en-US → en)
    pref = preferred_language.split("-")[0] if preferred_language and preferred_language != "na" else "en"

    # 1. Manual caption matching preferred language
    for t in manual:
        if t.language_code == preferred_language or t.language_code.startswith(pref):
            return t.language_code

    # 2. Any manual caption
    if manual:
        return manual[0].language_code

    # 3. Generated caption matching preferred language
    for t in generated:
        if t.language_code == preferred_language or t.language_code.startswith(pref):
            return t.language_code

    # 4. Any generated caption
    if generated:
        return generated[0].language_code

    # 5. Fallback: first available
    for t in transcript_list:
        return t.language_code

    raise NoTranscriptFound("No transcripts available")


def fetch_transcript(video_id: str, preferred_language: str = "en") -> dict:
    """
    Fetch transcript segments for a video.
    Returns:
        {
            "language": "en",
            "is_generated": bool,
            "segments": [{"text": "...", "start": 0.0, "duration": 2.5}, ...],
            "full_text": "Hello and welcome Today we'll discuss...",
        }
    Raises:
        TranscriptsDisabled, NoTranscriptFound, VideoUnavailable
    """
    proxies = get_proxies()
    transcript_list = YouTubeTranscriptApi.list_transcripts(video_id, proxies=proxies)
    language = select_transcript_language(transcript_list, preferred_language)
    segments = YouTubeTranscriptApi.get_transcript(video_id, languages=[language], proxies=proxies)

    # Determine if selected track is generated
    is_generated = True
    for t in transcript_list:
        if t.language_code == language:
            is_generated = t.is_generated
            break

    full_text = " ".join(seg["text"] for seg in segments)

    return {
        "language": language,
        "is_generated": is_generated,
        "segments": segments,
        "full_text": full_text,
    }
```

### 5.6 `storage/state.py`

```python
import json
from pathlib import Path
from datetime import datetime, timezone

DEFAULT_STATE = {
    "channel_id": None,
    "uploads_playlist_id": None,
    "next_page_token": None,
    "total_discovered": 0,
    "total_processed": 0,
    "total_success": 0,
    "total_skipped": 0,
    "total_failed": 0,
    "is_complete": False,
    "last_run_at": None,
}


def load_state(path: Path) -> dict:
    if path.exists():
        return json.loads(path.read_text())
    return dict(DEFAULT_STATE)


def save_state(path: Path, state: dict) -> None:
    state["last_run_at"] = datetime.now(timezone.utc).isoformat()
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(json.dumps(state, indent=2))
```

### 5.7 `storage/writer.py`

```python
import json
from pathlib import Path
from datetime import datetime, timezone

def video_dir(data_dir: Path, channel_id: str, video_id: str) -> Path:
    return data_dir / "channels" / channel_id / "videos" / video_id


def is_already_fetched(data_dir: Path, channel_id: str, video_id: str) -> bool:
    """Idempotency: skip if transcript.json exists with status success."""
    status_path = video_dir(data_dir, channel_id, video_id) / "status.json"
    if not status_path.exists():
        return False
    status = json.loads(status_path.read_text())
    return status.get("status") == "success"


def write_video_result(
    data_dir: Path,
    channel_id: str,
    metadata: dict,
    transcript: dict | None,
    status: str,
    error_message: str | None = None,
) -> None:
    vdir = video_dir(data_dir, channel_id, metadata["youtube_video_id"])
    vdir.mkdir(parents=True, exist_ok=True)

    metadata["fetched_at"] = datetime.now(timezone.utc).isoformat()
    (vdir / "metadata.json").write_text(json.dumps(metadata, indent=2))

    if transcript:
        (vdir / "transcript.json").write_text(json.dumps(transcript, indent=2))

    (vdir / "status.json").write_text(json.dumps({
        "status": status,          # success | no_captions | error | skipped
        "error_message": error_message,
        "updated_at": datetime.now(timezone.utc).isoformat(),
    }, indent=2))
```

### 5.8 `batch/runner.py` — main loop

```python
import time
from pathlib import Path
from channel_transcripts.config import DATA_DIR, REQUEST_DELAY_SECONDS
from channel_transcripts.youtube.client import build_youtube_client
from channel_transcripts.youtube.channel import resolve_channel, list_playlist_videos
from channel_transcripts.youtube.video import fetch_video_info
from channel_transcripts.youtube.transcript import fetch_transcript
from channel_transcripts.storage.state import load_state, save_state
from channel_transcripts.storage.writer import is_already_fetched, write_video_result
from channel_transcripts.batch.digest import write_batch_digest
from youtube_transcript_api._errors import TranscriptsDisabled, NoTranscriptFound, VideoUnavailable


def run_batch(
    channel_input: str,
    batch_size: int = 20,
    resume: bool = False,
    data_dir: Path | None = None,
) -> dict:
    """
    Process up to `batch_size` videos from a channel.
    Returns run summary dict (also written to digest).
    """
    data_dir = Path(data_dir or DATA_DIR)
    youtube = build_youtube_client()
    channel = resolve_channel(youtube, channel_input)
    channel_id = channel["channel_id"]

    # Persist channel metadata
    channel_path = data_dir / "channels" / channel_id / "channel.json"
    channel_path.parent.mkdir(parents=True, exist_ok=True)
    channel_path.write_text(json.dumps(channel, indent=2))

    state_path = data_dir / "channels" / channel_id / "batch_state.json"
    state = load_state(state_path) if resume else {
        **load_state(state_path),
        "next_page_token": None,
        "is_complete": False,
    }

    state["channel_id"] = channel_id
    state["uploads_playlist_id"] = channel["uploads_playlist_id"]

    run_stats = {
        "attempted": 0, "success": 0, "skipped": 0,
        "failed": 0, "failures": [],
    }

    if state.get("is_complete"):
        return {"message": "Channel already fully processed", **run_stats}

    page_token = state.get("next_page_token")
    remaining = batch_size

    while remaining > 0:
        page = list_playlist_videos(
            youtube, channel["uploads_playlist_id"],
            page_token=page_token,
            max_results=min(remaining, 50),
        )
        video_ids = page["video_ids"]
        if not video_ids:
            state["is_complete"] = True
            break

        state["total_discovered"] += len(video_ids)

        for video_id in video_ids:
            if remaining <= 0:
                break
            remaining -= 1
            run_stats["attempted"] += 1

            if is_already_fetched(data_dir, channel_id, video_id):
                run_stats["skipped"] += 1
                state["total_skipped"] = state.get("total_skipped", 0) + 1
                continue

            try:
                metadata = fetch_video_info(youtube, video_id)
                transcript = fetch_transcript(
                    video_id,
                    preferred_language=metadata.get("original_language", "en"),
                )
                write_video_result(
                    data_dir, channel_id, metadata, transcript, status="success"
                )
                run_stats["success"] += 1
                state["total_success"] = state.get("total_success", 0) + 1

            except (TranscriptsDisabled, NoTranscriptFound) as e:
                metadata = fetch_video_info(youtube, video_id)
                write_video_result(
                    data_dir, channel_id, metadata, None,
                    status="no_captions", error_message=str(e),
                )
                run_stats["failed"] += 1
                run_stats["failures"].append({"video_id": video_id, "reason": "no_captions"})
                state["total_failed"] = state.get("total_failed", 0) + 1

            except Exception as e:
                run_stats["failed"] += 1
                run_stats["failures"].append({"video_id": video_id, "reason": str(e)})
                state["total_failed"] = state.get("total_failed", 0) + 1
                # Write minimal status if metadata fetch also failed
                write_video_result(
                    data_dir, channel_id,
                    {"youtube_video_id": video_id},
                    None, status="error", error_message=str(e),
                )

            state["total_processed"] = state.get("total_processed", 0) + 1
            time.sleep(REQUEST_DELAY_SECONDS)

        page_token = page["next_page_token"]
        state["next_page_token"] = page_token
        if not page_token:
            state["is_complete"] = True
            break

    save_state(state_path, state)
    digest_path = write_batch_digest(data_dir, channel_id, channel, state, run_stats)
    run_stats["digest_path"] = str(digest_path)
    run_stats["next_page_token"] = state.get("next_page_token")
    run_stats["is_complete"] = state.get("is_complete", False)
    return run_stats
```

### 5.9 `cli.py`

```python
import argparse
from pathlib import Path
from channel_transcripts.batch.runner import run_batch
from channel_transcripts.config import DATA_DIR
from channel_transcripts.storage.state import load_state


def main():
    parser = argparse.ArgumentParser(description="Fetch YouTube channel transcripts in batches")
    sub = parser.add_subparsers(dest="command", required=True)

    fetch_p = sub.add_parser("fetch", help="Fetch transcripts for the next batch")
    fetch_p.add_argument("--channel", required=True, help="@handle, UC... id, or channel URL")
    fetch_p.add_argument("--batch-size", type=int, default=20)
    fetch_p.add_argument("--resume", action="store_true", help="Continue from batch_state.json")
    fetch_p.add_argument("--data-dir", default=DATA_DIR)

    status_p = sub.add_parser("status", help="Show batch progress for a channel")
    status_p.add_argument("--channel", required=True)
    status_p.add_argument("--data-dir", default=DATA_DIR)

    args = parser.parse_args()

    if args.command == "fetch":
        result = run_batch(args.channel, args.batch_size, args.resume, Path(args.data_dir))
        print(result)
    elif args.command == "status":
        # Resolve channel_id from existing channel.json or re-resolve
        print("Implement: read batch_state.json + channel.json and print summary")
```

---

## 6. YouTube API Call Sequence

```
1. resolve_channel
   └─ channels.list(forHandle=...) OR channels.list(id=UC...)
      → channel_id, uploads_playlist_id

2. list_playlist_videos (paginated)
   └─ playlistItems.list(playlistId=UU..., pageToken=..., maxResults=50)
      → [video_id, video_id, ...], next_page_token

3. For each video_id (up to batch_size):
   a. fetch_video_info
      └─ videos.list(part=snippet,contentDetails, id=video_id)
         → title, duration, tags, language, etc.

   b. fetch_transcript (NOT YouTube API — uses youtube-transcript-api)
      └─ YouTubeTranscriptApi.list_transcripts(video_id)
      └─ YouTubeTranscriptApi.get_transcript(video_id, languages=[lang])
         → segments[]

4. Persist JSON files + update batch_state.json

5. Repeat step 2 with next_page_token on next --resume run
```

---

## 7. Storage Schema

### Directory structure

```
data/channels/{channel_id}/
├── channel.json
├── batch_state.json
├── videos/{video_id}/
│   ├── metadata.json
│   ├── transcript.json
│   └── status.json
└── digests/batch_{timestamp}.md
```

### `channel.json`

```json
{
  "channel_id": "UCxxxxxxxxxxxxxxxxxx",
  "channel_name": "Example Channel",
  "handle": "@example",
  "uploads_playlist_id": "UUxxxxxxxxxxxxxxxxxx",
  "subscriber_count": 150000,
  "video_count": 342
}
```

### `batch_state.json`

```json
{
  "channel_id": "UCxxxxxxxxxxxxxxxxxx",
  "uploads_playlist_id": "UUxxxxxxxxxxxxxxxxxx",
  "next_page_token": "CAUQAA",
  "total_discovered": 120,
  "total_processed": 45,
  "total_success": 40,
  "total_skipped": 0,
  "total_failed": 5,
  "is_complete": false,
  "last_run_at": "2026-08-28T14:00:00+00:00"
}
```

### `videos/{video_id}/metadata.json`

```json
{
  "youtube_video_id": "dQw4w9WgXcQ",
  "youtube_url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
  "title": "Example Video Title",
  "channel_name": "Example Channel",
  "channel_id": "UCxxxxxxxxxxxxxxxxxx",
  "original_language": "en",
  "duration": "PT10M30S",
  "tags": ["tag1", "tag2"],
  "published_at": "2024-01-15T12:00:00Z",
  "description": "Video description...",
  "fetched_at": "2026-08-28T14:05:00+00:00"
}
```

### `videos/{video_id}/transcript.json`

```json
{
  "language": "en",
  "is_generated": true,
  "segments": [
    {"text": "Hello and welcome", "start": 0.0, "duration": 2.5},
    {"text": "Today we'll discuss...", "start": 2.5, "duration": 3.1}
  ],
  "full_text": "Hello and welcome Today we'll discuss..."
}
```

### `videos/{video_id}/status.json`

```json
{
  "status": "success",
  "error_message": null,
  "updated_at": "2026-08-28T14:05:00+00:00"
}
```

Status values: `success` | `no_captions` | `error` | `skipped`

---

## 8. Batch / Resume Protocol

### Idempotency rules

1. If `videos/{video_id}/status.json` has `status == "success"`, **skip** that video on all future runs.
2. If `status == "no_captions"` or `status == "error"`, **retry** on next run (optional: add `--retry-failed` flag).
3. `batch_state.json` holds the `next_page_token` — the cursor into the uploads playlist.
4. `--resume` continues from saved `next_page_token`; without it, a new run resets the token to `None` (restarts from newest videos).

### Recommended workflow

```bash
# Batch 1 — newest 20 videos
python -m channel_transcripts fetch --channel "@somehandle" --batch-size 20

# Batch 2 — next 20 videos
python -m channel_transcripts fetch --channel "@somehandle" --batch-size 20 --resume

# Check progress
python -m channel_transcripts status --channel "@somehandle"

# Repeat until is_complete=true in batch_state.json
```

### Rate limiting

- Sleep `REQUEST_DELAY_SECONDS` (default 0.5s) between transcript fetches.
- On YouTube API 403/quota errors: exponential backoff (1s, 2s, 4s), max 3 retries.
- Transcript API has no documented quota but may rate-limit by IP — use proxy if blocked.

---

## 9. Batch Digest Format

Each run writes `data/channels/{channel_id}/digests/batch_{YYYYMMDD_HHMMSS}.md`.

### Template (`batch/digest.py`)

```python
from datetime import datetime, timezone
from pathlib import Path

def write_batch_digest(data_dir, channel_id, channel, state, run_stats) -> Path:
    ts = datetime.now(timezone.utc).strftime("%Y%m%d_%H%M%S")
    digest_dir = data_dir / "channels" / channel_id / "digests"
    digest_dir.mkdir(parents=True, exist_ok=True)
    path = digest_dir / f"batch_{ts}.md"

    resume_cmd = (
        f'python -m channel_transcripts fetch --channel "{channel.get("handle") or channel_id}" '
        f'--batch-size 20 --resume'
    )

    content = f"""# Batch Digest — {channel["channel_name"]}

**Run at:** {datetime.now(timezone.utc).isoformat()}
**Channel ID:** {channel_id}
**Handle:** {channel.get("handle", "N/A")}

## This Run

| Metric | Count |
|--------|-------|
| Attempted | {run_stats["attempted"]} |
| Success | {run_stats["success"]} |
| Skipped (already fetched) | {run_stats["skipped"]} |
| Failed | {run_stats["failed"]} |

## Cumulative

| Metric | Count |
|--------|-------|
| Total discovered | {state.get("total_discovered", 0)} |
| Total processed | {state.get("total_processed", 0)} |
| Total success | {state.get("total_success", 0)} |
| Total failed | {state.get("total_failed", 0)} |

## Failures

"""
    if run_stats["failures"]:
        for f in run_stats["failures"]:
            content += f"- `{f['video_id']}` — {f['reason']}\n"
    else:
        content += "None\n"

    content += f"""
## Progress

- **Next page token:** `{state.get("next_page_token") or "None (complete)"}`
- **Complete:** {state.get("is_complete", False)}

## Resume Command

```bash
{resume_cmd if not state.get("is_complete") else "# All videos processed — no resume needed"}
```
"""
    path.write_text(content)
    return path
```

---

## 10. Known Limitations

| Limitation | Detail |
|------------|--------|
| **No captions = no transcript** | `youtube-transcript-api` only fetches existing caption tracks. No yt-dlp / speech-to-text fallback in v1. |
| **YouTube API quota** | Default 10k units/day. Large channels may need quota increase or multi-day batching. |
| **Proxy dependency** | Datacenter/cloud IPs are often blocked for transcript scraping. Proxy likely required in production. |
| **Auto-generated captions** | May be lower quality than manual captions. Language selection prefers manual when available. |
| **Playlist order** | Uploads playlist returns newest-first by default. |
| **Private/unlisted videos** | Metadata may fail; transcripts unavailable for private videos. |
| **Shorts** | Included in uploads playlist; may lack captions more often than long-form videos. |

---

## 11. Phase 2 — LLM Digest (Reference from HTFBI)

Not in v1 scope. When ready, port from `ai_agent/llama3_agent.py`:

### Pipeline

```
transcript segments
  → transform_into_chunks()     # ~28k chars per chunk
  → analyse_chunks()            # Groq agent_one per chunk (custom prompt)
  → combine_analyzed_chunks()
  → agent_two()                 # Synthesis pass
  → translator()                # English output
  → per-video digest.json
```

### Key functions to port

```python
# From ai_agent/llama3_agent.py

def transform_into_chunks(transcript: list[dict]) -> list[str]:
    """Split segment list into ~28000-char strings."""

def get_agent_response(transcript: list[dict], agent_role: str) -> str:
    """3-stage Groq pipeline. Model: llama-3.1-8b-instant. Requires GROQ_API_KEY."""
```

### Suggested Phase 2 storage

```
videos/{video_id}/digest.json
{
  "agent_role": "...",
  "summary": "...",
  "model": "llama-3.1-8b-instant",
  "created_at": "..."
}
```

### Phase 2 vault / tagging

User will define later. Recommended starting point:

- Index `full_text` + `metadata.json` fields into a searchable vault (Obsidian, custom SQLite, or vector store).
- Tags could come from: YouTube tags, LLM-extracted topics, manual labels.
- The JSON-on-disk layout in this doc is designed to be consumed by any downstream tool.

---

## 12. Acceptance Criteria

The new repo is done when an agent can:

1. **Resolve a channel** from `@handle`, URL, or `UC...` ID and write `channel.json`.
2. **Fetch batch 1** (`--batch-size 20`) — metadata + transcripts stored under `data/channels/{id}/videos/`.
3. **Fetch batch 2** with `--resume` — picks up at `next_page_token`, does not re-fetch successful videos.
4. **Skip idempotently** — re-running the same batch skips videos with `status: success`.
5. **Handle failures gracefully** — videos without captions get `status: no_captions`; batch continues.
6. **Write a digest** — `digests/batch_{timestamp}.md` with counts, failures, and resume command.
7. **Report status** — `status` command shows cumulative progress from `batch_state.json`.
8. **Run without Django** — standalone Python CLI, only the 4 core packages (+ optional groq).

### Smoke test commands

```bash
pip install -r requirements.txt
cp .env.example .env
# Fill in YT_API_KEY

python -m channel_transcripts fetch --channel "@GoogleDevelopers" --batch-size 5
python -m channel_transcripts fetch --channel "@GoogleDevelopers" --batch-size 5 --resume
python -m channel_transcripts status --channel "@GoogleDevelopers"

# Verify:
# - data/channels/UC.../videos/*/transcript.json exists for successful videos
# - batch_state.json has next_page_token after batch 1
# - digests/batch_*.md written after each run
```

---

## Quick Reference: Source → New Mapping

| Source (HTFBI) | New module | Status |
|----------------|------------|--------|
| `extract_video_id()` | `youtube/video.py` | Copy as-is |
| `fetch_video_info()` | `youtube/video.py` | Copy + return dict |
| `validate_transcript_language()` | `youtube/transcript.py` | Rewrite |
| `fetch_video_transcript()` | `youtube/transcript.py` | Refactor (no ORM) |
| `Video` model fields | `metadata.json` schema | Reference |
| `Transcript.transcript_text` | `transcript.json` schema | Reference + add `full_text` |
| `NoteCreationSerializer` skip logic | `storage/writer.is_already_fetched()` | Reimplement |
| `get_agent_response()` | Phase 2 `digest.py` | Defer |
| *(missing)* | `youtube/channel.py` | Build new |
| *(missing)* | `batch/runner.py` | Build new |
| *(missing)* | `batch/digest.py` | Build new |
