# Poem Flow

A small [crewAI](https://crewai.com) Flow. It picks a random sentence count from 1 to 5, asks a one-agent crew to write a light-hearted poem about crewAI with that many sentences, and saves the result to `poem.txt` in the folder you run it from. The `poem.txt` in this folder is a sample run.

## How it works

`src/poem_flow/main.py` defines `PoemFlow` with three steps:

1. `generate_sentence_count` sets `sentence_count` to a random number from 1 to 5.
2. `generate_poem` runs `PoemCrew` with `{"sentence_count": ...}` as input.
3. `save_poem` writes the poem to `poem.txt`.

The crew lives in `src/poem_flow/crews/poem_crew/`:

- `poem_crew.py`: one agent (`poem_writer`) and one task (`write_poem`), run sequentially.
- `config/agents.yaml` and `config/tasks.yaml`: the agent's role and the task prompt. Both use `{sentence_count}`.

`src/poem_flow/tools/custom_tool.py` is the crewAI template's example tool; no agent loads it.

## Setup

Python 3.10 to 3.13, with either of these:

- the course environment from the [repo README](../README.md): `pip install -r requirements.txt` at the repo root (crewAI 0.83.0), or
- this folder's own lock: `uv sync` inside `03 - poem_flow` (crewAI 0.79.4).

Then create the `.env`:

```bash
cd "03 - poem_flow"
cp .env.example .env
```

Set `OPENAI_API_KEY` in `.env`. `MODEL` picks the agent's model: this crewAI version reads `OPENAI_MODEL_NAME`, then `MODEL`, and falls back to `gpt-4o-mini`.

`.env.example` ships `MODEL=gpt-4o`. OpenAI shuts down `gpt-4o` and `gpt-4o-mini` on 2027-01-14 ([deprecations](https://developers.openai.com/api/docs/deprecations)). After that date `MODEL` has to name a model your key can still call, and newer models have not been tested with the crewAI 0.x version this folder pins.

## Run

From the `03 - poem_flow` folder:

```bash
python src/poem_flow/main.py          # course environment
uv run python src/poem_flow/main.py   # after uv sync
```

The poem prints to the terminal and is saved to `poem.txt`.

Do not use `crewai run` here. `main.py` imports the crew as `from crews.poem_crew.poem_crew import PoemCrew`, which only resolves when `src/poem_flow` is the script's own folder. `crewai run` on crewAI 0.79 and 0.83 calls `uv run run_crew`, a script this `pyproject.toml` does not define, and `uv run kickoff` stops with `ModuleNotFoundError: No module named 'crews'`.
