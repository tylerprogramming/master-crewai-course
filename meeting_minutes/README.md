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
