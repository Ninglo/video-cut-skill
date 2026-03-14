# Setup

## Companion toolkit

This skill expects the companion toolkit repo to be checked out locally:

```bash
git clone https://github.com/Ninglo/video-cut.git
cd video-cut
```

## Python environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Required env vars in `.env` or the shell:

```dotenv
VOLC_APP_ID=your_volcengine_app_id
VOLC_TOKEN=your_volcengine_access_token
TOS_BUCKET=your-private-tos-bucket
TOS_PREFIX=video-cut-tmp
```

## External tools

Make sure these are installed and reachable on `PATH`:

- `ffmpeg`
- `ffprobe`
- `tosutil`

Optional overrides:

- `FFMPEG_BIN`
- `FFPROBE_BIN`
- `TOSUTIL_BIN`
- `VIDEO_CUT_INFO_FILE`

## Expected outputs

The workflow should produce:

- `/tmp/vc_transcript.json` — ASR transcript
- `/tmp/vc_cuts.json` — cut ranges in seconds
- `/tmp/vc_raw_annotated.md` — full transcript with cuts marked
- `/tmp/vc_kept_content.md` — kept content stitched into readable prose
