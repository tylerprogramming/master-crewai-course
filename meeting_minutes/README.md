# Meeting Minutes Flow

A [crewAI](https://crewai.com) Flow that turns a recorded meeting into minutes and a Gmail draft. It transcribes `src/meeting_minutes/EarningsCall.wav`, has one crew summarize it and write the minutes, and has a second crew save the minutes as a draft in your Gmail account. Nothing is sent; you review the draft in Gmail.

## How it works

`src/meeting_minutes/main.py` defines `MeetingMinutesFlow` with three steps:

1. `transcribe_meeting` splits `EarningsCall.wav` into one-minute chunks (`chunk_0.wav`, `chunk_1.wav`, ... in the folder you run from) and transcribes each with OpenAI `gpt-transcribe` ($0.0045/min). It used `whisper-1`, which OpenAI removes from the API on 2027-02-26 ([deprecations](https://developers.openai.com/api/docs/deprecations)).
2. `generate_meeting_minutes` runs `MeetingMinutesCrew` (`crews/meeting_minutes_crew/`) on the transcript. The summarizer agent writes `summary.txt`, `action_items.txt` and `sentiment.txt` into a `meeting_minutes/` folder with crewAI's `FileWriterTool`, and the writer agent turns them into a markdown minutes document.
3. `create_draft_meeting_minutes` runs `GmailCrew` (`crews/gmailcrew/`). Its agent calls `GmailTool`, which creates a draft from `GMAIL_SENDER` to `GMAIL_RECIPIENT` with the subject "Meeting Minutes".

`kickoff()` wraps the run in an AgentOps session and calls `plot()`, which writes `crewai_flow.html`.

The `chunk_*.wav`, `crewai_flow.html` and `meeting_minutes/*.txt` files in this folder are output from a sample run. `src/meeting_minutes/tools/custom_tool.py` is the crewAI template's example tool; no agent loads it.

`pyproject.toml` lists everything the flow imports beyond crewAI: `agentops` (capped below 0.4, because `kickoff()` uses the 0.3 session API and `@record_tool`), `pydub` for chunking the audio (plus `audioop-lts` on Python 3.13), and the Google client libraries and `markdown` for the Gmail draft tool.

## Setup

Use the course environment from the [repo README](../README.md): Python 3.11 and `pip install -r requirements.txt` at the repo root. It pins crewAI 0.83.0, crewai-tools 0.14.0 and agentops 0.3.17. Stay on 3.11: crewai-tools 0.14.0 imports `distutils`, which Python 3.12 removed from the standard library.

Then, in this folder:

```bash
cd meeting_minutes
cp .env.example .env
```

Fill in `.env`:

- `OPENAI_API_KEY`: transcription and both crews.
- `MODEL`: the crews' model. Left empty, this crewAI version reads `OPENAI_MODEL_NAME`, then `MODEL`, and falls back to `gpt-4o-mini`. OpenAI shuts down `gpt-4o` and `gpt-4o-mini` on 2027-01-14; after that `MODEL` has to name a model your key can still call, and newer models have not been tested with crewAI 0.83.
- `AGENTOPS_API_KEY`: `kickoff()` opens an AgentOps session with it.
- `GMAIL_SENDER` and `GMAIL_RECIPIENT`: the draft's From and To addresses.

For Gmail, create an OAuth client of type Desktop app in Google Cloud Console with the Gmail API enabled, and save its JSON as `src/meeting_minutes/crews/gmailcrew/tools/credentials.json`. The first run opens a browser to authorize the `gmail.compose` scope and saves `token.json` next to it. Both paths are in the repo's `.gitignore`; keep them out of git.

## Run

From the `meeting_minutes` folder:

```bash
python src/meeting_minutes/main.py
```

`FileWriterTool` does not overwrite by default, so with the sample files in `meeting_minutes/` still there the summarizer may report that the files already exist. Delete them first for fresh output.

Do not use `crewai run` here. `main.py` imports the crews as `from crews.meeting_minutes_crew...` and `from crews.gmailcrew...`, which only resolve when `src/meeting_minutes` is the script's own folder. `crewai run` on crewAI 0.83 calls `uv run run_crew`, a script this `pyproject.toml` does not define, and `uv run kickoff` stops with `ModuleNotFoundError: No module named 'crews'`.
