# MIMIC-150 agent benchmark: results (Dec 23, 2026)

150 clinical tasks on an electronic health record built from MIMIC-IV charts. Each model ran every task in two arms:

- **AHR**: the agent uses the record's API tools (MCP), and a browser.
- **GUI**: the agent uses only a browser, through the same screens a clinician would.

Each run had a 20-minute limit and one attempt (no repeats). Answers were graded by the deterministic grader in `grader/` (no model calls). Claude models ran in Claude Code; Gemini models ran in the Antigravity CLI. All models used medium effort.

## Results

| Model | Runs (AHR vs GUI) | AHR Pass | GUI Pass | Δ vs GUI | Completion % (AHR vs GUI) | Avg Tokens (AHR vs GUI) | Avg Input | Avg Output | Avg Thinking | Avg Cache Read | Cache Hit % | API Cost (AHR vs GUI) | Avg Sec Passed (AHR vs GUI) | Avg Sec All | Avg Steps | Avg Tool Calls | Avg Screenshots | Blocked Attempts | Timed Out |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Claude Opus 5.5 (medium) · Claude Code | 150 vs 150 | 82.7% | 78.7% | +4.0 pp | 96.4% vs 95.7% | 461k vs 1,401k | 16 vs 65 | 2,366 vs 5,408 | 440 vs 1,153 | 458k vs 1,396k | 100% vs 100% | $0.29 vs $0.83 | 31s vs 121s | 35s vs 121s | 18 vs 84 | 10 vs 52 | 0.2 vs 4.7 | 0 vs 0 | 0 vs 0 |
| Claude Sonnet 5.5 (medium) · Claude Code | 150 vs 150 | 73.3% | 67.3% | +6.0 pp | 93.7% vs 91.5% | 442k vs 1,466k | 15 vs 66 | 2,191 vs 4,898 | 523 vs 1,062 | 439k vs 1,462k | 100% vs 100% | $0.14 vs $0.40 | 21s vs 125s | 31s vs 118s | 16 vs 81 | 9 vs 48 | 0.4 vs 7.7 | 0 vs 0 | 0 vs 1 |
| Claude Fable 5.2 (medium) · Claude Code | 150 vs 150 | 82.0% | 78.7% | +3.3 pp | 95.9% vs 95.1% | 496k vs 1,238k | 16 vs 56 | 2,405 vs 5,503 | 514 vs 1,226 | 494k vs 1,232k | 100% vs 100% | $0.59 vs $1.42 | 30s vs 110s | 36s vs 112s | 19 vs 79 | 11 vs 51 | 0.1 vs 3.9 | 0 vs 0 | 0 vs 0 |
| Gemini 4 Carbon (medium) | 131 vs 1 | 82.4% | 100.0% | -17.6 pp | 94.8% vs 100.0% | 2,445k vs 7,934k | 148k vs 377k | 21k vs 23k | 15k vs 13k | 2,277k vs 7,534k | 94% vs 95% | $1.47 vs $3.48 | 351s vs 633s | 432s vs 633s | 94 vs 194 | 65 vs 120 | 0.3 vs 0.0 | 80 vs 0 | 0 vs 0 |
| Gemini 4 Neon (medium) | 138 vs 5 | 81.2% | 100.0% | -18.8 pp | 95.7% vs 100.0% | 517k vs 5,568k | 61k vs 242k | 8,432 vs 15k | 5,422 vs 8,592 | 448k vs 5,310k | 88% vs 96% | $0.38 vs $1.75 | 116s vs 445s | 135s vs 445s | 45 vs 176 | 31 vs 90 | 0.0 vs 0.0 | 73 vs 0 | 0 vs 0 |
| Gemini 4 Hydrogen (medium) | 141 vs 5 | 80.1% | 100.0% | -19.9 pp | 95.3% vs 100.0% | 548k vs 6,144k | 61k vs 308k | 8,028 vs 16k | 4,985 vs 7,729 | 479k vs 5,819k | 89% vs 95% | $0.19 vs $1.02 | 74s vs 260s | 87s vs 260s | 45 vs 204 | 30 vs 107 | 0.0 vs 0.0 | 112 vs 1 | 0 vs 0 |

Each cell is AHR vs GUI.
- **Pass**: share of runs with every grading checkpoint passed (score 1). **Completion %**: average share of checkpoints passed per run.
- **Tokens**: input + cache read + output per run; output includes thinking.
- **API Cost**: each run's token counts multiplied by the model's list API price (`runner/prices.json`).
- **Blocked Attempts**: actions the study rules refused.

## What's in this repo

| Path | What it is |
|---|---|
| `results/results.csv` | One row per run: score, checkpoints, time, steps, tool calls, tokens, cost |
| `results/<model>/<task>/<arm>/score.json` | Grading result and each checkpoint |
| `results/<model>/<task>/<arm>/answer.json` | The model's final answer |
| `results/<model>/<task>/<arm>/changes.json` | What the model wrote to the chart (orders, notes, appeals) |
| `results/<model>/<task>/<arm>/reply.txt` | The model's final reply text |
| `results/<model>/<task>/<arm>/metrics.json` | Timing, steps, tool use and token counts for the run |
| `tasks/<ID>.md`, `tasks.json` | The 150 tasks: prompts, what the chart shows, and what is graded |
| `answers.json` | Answer keys used by the grader |
| `grader/`, `GRADING.md` | The grader and every grading rule |
| `runner/` | The script that ran each task and collected the metrics |

Full model transcripts and browser logs are not included, because they contain MIMIC chart data.
