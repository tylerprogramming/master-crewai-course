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
