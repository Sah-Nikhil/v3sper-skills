# Benchmark context

Read this file when revisiting the routing table or comparing models. The numbers are dated observations, not routing rules, task success rates, or subscription quota estimates.

## Slopalytics snapshot, 2026-11-07

Values were read from the site's versioned data bundle (`/assets/index-sOLjKtqM.js`) behind [this chart](https://slopalytics.com/?frontier=true&hide-reasoning=max,none&models=gpt-6-astra,gpt-6-luna,claude-opus-5-5,gpt-6-sol,gpt-6-1-terra,claude-haiku-5-5,claude-sonnet-5-5&linear=cost-intelligence,speed-intelligence&chart=speed-intelligence). The page renders its data with JavaScript, so a plain page fetch returns an empty shell. "Score" is the Artificial Analysis Intelligence Index, a weighted composite of knowledge, coding, science, and general evaluations. Cost is API-equivalent dollars per benchmark task. Time is seconds per benchmark task. NA means the bundle holds no value.

| Model | Effort | Score | Cost/task | Output tokens/s | Time/task |
|---|---|---:|---:|---:|---:|
| GPT-6 Astra | low | 43.0 | $1.424 | 48.3 | 189 s |
| GPT-6 Astra | medium | 51.5 | $2.732 | 59.0 | 304 s |
| GPT-6 Astra | high | 54.8 | $3.239 | 62.7 | 372 s |
| GPT-6 Astra | xhigh | 55.3 | $3.659 | 68.2 | 391 s |
| Claude Opus 5.5 | low | 34.5 | $0.976 | 82.1 | 147 s |
| Claude Opus 5.5 | medium | 48.1 | $2.451 | 81.9 | 337 s |
| Claude Opus 5.5 | high | 51.7 | $3.465 | 80.5 | 464 s |
| Claude Opus 5.5 | xhigh | 57.0 | $6.047 | 84.1 | 779 s |
| Claude Sonnet 5.5 | low | 25.3 | $0.511 | 109.4 | 121 s |
| Claude Sonnet 5.5 | medium | 30.3 | $0.781 | 108.8 | 178 s |
| Claude Sonnet 5.5 | high | 41.1 | $1.636 | 115.1 | 332 s |
| Claude Sonnet 5.5 | xhigh | 49.6 | $4.092 | 112.9 | 691 s |
| GPT-6.1 Sol | low | 34.5 | $0.161 | 60.9 | 104 s |
| GPT-6.1 Sol | medium | 46.1 | $0.359 | 58.9 | 231 s |
| GPT-6.1 Sol | high | 50.2 | $0.591 | 69.9 | 322 s |
| GPT-6.1 Sol | xhigh | 52.3 | $0.764 | 69.6 | 436 s |
| GPT-6.1 Terra | low | 29.2 | $0.071 | 91.0 | 48 s |
| GPT-6.1 Terra | medium | 38.1 | $0.169 | 91.0 | 118 s |
| GPT-6.1 Terra | high | 42.3 | $0.259 | 90.9 | 182 s |
| GPT-6.1 Terra | xhigh | 45.0 | $0.401 | 90.9 | 287 s |
| Claude Haiku 5.5 | low | 18.6 | $0.044 | 185.0 | 98 s |
| Claude Haiku 5.5 | medium | 24.6 | $0.092 | 175.1 | 193 s |
| Claude Haiku 5.5 | high | 29.6 | $0.159 | 186.7 | 298 s |
| Claude Haiku 5.5 | xhigh | 34.3 | $0.248 | 196.0 | 441 s |
| GPT-6 Luna | low | 9.7 | $0.005 | 119.0 | 28 s |
| GPT-6 Luna | medium | 18.3 | $0.042 | NA | NA |
| GPT-6 Luna | high | 21.4 | $0.073 | 122.0 | 269 s |
| GPT-6 Luna | xhigh | 23.3 | $0.104 | 122.6 | 357 s |

GPT-6.1 Sol is in the bundle but was not selected in the chart URL above, so its rows come from the same bundle (add `gpt-6-1-sol` to the URL's `models` list to see it). At max effort it reaches 54.5 for $1.27, still just below Astra high (54.8). GPT-6 Sol (`gpt-6-sol`) is a different, older model, marked deprecated in the bundle with no score, cost, or time values.

### Coding sub-index

The bundle also carries a coding-only index. The table compares the models that matter for implementation and review.

| Model | Medium | High | Xhigh |
|---|---|---|---|
| Claude Opus 5.5 | 40.9 / $2.64 | 44.2 / $3.54 | 50.1 / $7.41 |
| GPT-6 Astra | 41.7 / $3.45 | 45.7 / $3.88 | 48.7 / $4.77 |
| GPT-6.1 Sol | 39.2 / $0.49 | 42.6 / $0.71 | 44.7 / $0.83 |
| GPT-6.1 Terra | 33.7 / $0.27 | 39.2 / $0.41 | 40.7 / $0.61 |

Per dollar, Opus beats Astra on the coding index at medium (15.5 against 12.1 points per dollar) and high (12.5 against 11.8), and Astra wins at xhigh. On the overall index, Opus wins at low and medium only. Opus also writes faster (about 81 against 63 output tokens per second) but uses about 2.6 times as many tokens per task at high effort, so it takes longer per task.

## Model generations side by side

Every OpenAI generation the user asked about, from the same bundle. Score and coding are the overall and coding-only indexes; cost is per benchmark task; price is list price per million input and output tokens. Deprecated models carry only speed and price in the bundle, so their scores are n/a here; older archived figures, where found, are listed below.

| Model | Effort | Score | Cost/task | Coding | Coding cost | Output tok/s | List price in/out |
|---|---|---:|---:|---:|---:|---:|---|
| GPT-6.1 Sol | medium | 46.2 | $0.36 | 39.2 | $0.49 | 58.9 | $2 / $10 |
| GPT-6.1 Sol | high | 50.2 | $0.59 | 42.7 | $0.71 | 69.9 | $2 / $10 |
| GPT-6.1 Sol | xhigh | 52.3 | $0.76 | 44.7 | $0.83 | 69.6 | $2 / $10 |
| GPT-6 Sol (deprecated) | high | n/a | n/a | n/a | n/a | 113.1 | $2 / $10 |
| GPT-5.6 Sol (deprecated) | high | n/a | n/a | n/a | n/a | 83.2 | $4 / $20 |
| GPT-6 Astra | medium | 51.5 | $2.73 | 41.7 | $3.45 | 59.0 | $10 / $50 |
| GPT-6 Astra | high | 54.8 | $3.24 | 45.7 | $3.88 | 62.7 | $10 / $50 |
| GPT-6 Astra | xhigh | 55.3 | $3.66 | 48.7 | $4.77 | 68.2 | $10 / $50 |
| GPT-6.1 Terra | medium | 38.1 | $0.17 | 33.7 | $0.26 | 91.0 | $1 / $5 |
| GPT-6.1 Terra | high | 42.3 | $0.26 | 39.2 | $0.41 | 90.9 | $1 / $5 |
| GPT-6.1 Terra | xhigh | 45.0 | $0.40 | 40.7 | $0.60 | 90.9 | $1 / $5 |
| GPT-5.6 Terra (deprecated) | high | n/a | n/a | n/a | n/a | 117.0 | $2 / $12 |
| GPT-6 Luna | low | 9.7 | $0.005 | 1.3 | $0.01 | 119.0 | $0.10 / $0.50 |
| GPT-6 Luna | medium | 18.3 | $0.04 | 8.7 | $0.06 | n/a | $0.10 / $0.50 |
| GPT-6 Luna | high | 21.4 | $0.07 | 13.0 | $0.10 | 122.0 | $0.10 / $0.50 |
| GPT-5.6 Luna (deprecated) | high | n/a | n/a | n/a | n/a | 121.0 | $0.20 / $1.20 |
| Claude Opus 5.5 | medium | 48.1 | $2.45 | 40.9 | $2.64 | 81.9 | $4 / $20 |
| Claude Opus 5.5 | high | 51.7 | $3.46 | 44.2 | $3.54 | 80.5 | $4 / $20 |
| Claude Opus 5.5 | xhigh | 57.0 | $6.05 | 50.1 | $7.41 | 84.1 | $4 / $20 |
| Claude Haiku 5.5 | medium | 24.6 | $0.09 | 15.7 | $0.12 | 175.1 | $0.10 / $0.50 |
| Claude Haiku 5.5 | high | 29.6 | $0.16 | 22.6 | $0.22 | 186.7 | $0.10 / $0.50 |

No 6.0 Terra exists in the bundle (Terra went from 5.6 to 6.1). Each deprecated model also has low, medium, and xhigh rows with the same gaps.

## What the snapshot supports

- Luna low is cheap and quick per task because it does little reasoning. At comparable scores, Luna medium and Haiku low cost about the same.
- GPT-6.1 Sol high is the best value for review and research: 50.2 for $0.59, about 92 percent of Astra high's 54.8 at under a fifth of its $3.24, and well above Terra high's 42.3 for $0.26. Sol xhigh adds only 2.1 points for 29 percent more cost, so it is reserved for hard cases. Astra keeps only the riskiest work, where the last few points justify the cost.
- On the coding index, Sol xhigh (44.7 for $0.83) matches Opus high (44.2 for $3.54) at about a quarter of the cost. Opus stays the implementation owner by the user's preference and because Claude and Codex draw on separate allowances.
- Terra is the cheapest Codex model that reaches a mid-range score (38 to 45), well above any Luna effort. Luna gives more raw score per dollar but at a level too low for review, research, or browser work. Terra suits routine Codex work on capability, with OpenAI positioning it for computer use and writing.
- Astra high scores slightly above Opus high (54.8 against 51.7) at a slightly lower benchmark cost ($3.24 against $3.47). The composite does not measure review defect detection. Astra is held for the riskiest reviews because it is the strongest Codex model, not because a review benchmark ranks it first.
- The index does not measure code review recall, source verification, page extraction, browser use, or desktop use. Vendor task benchmarks (FrontierCode, Terminal-Bench, OSWorld, Mind2Web) use different harnesses and slices, so avoid cross-vendor percentage comparisons.

## Page fetch trial, 2026-11-07

Both agents were asked to extract the chart data from the URL above.

| Route | Wall time | Result |
|---|---|---|
| Claude Code `web-fetch` agent | 7.7 s, about 6k tokens | Empty shell; reported the JavaScript rendering cause correctly. |
| T3 child, `gpt-6-luna` low | about 27 s plus child startup | Empty shell; found the bundle path but did not read it; misread `hide-reasoning` as the efforts shown. |
| T3 child, `gpt-6-sol` high | longer research run | Retrieved the bundle over HTTP and extracted every point. |

Tool access decided this task more than model choice. Claude Code WebFetch does not run scripts, and the Codex child had no fetch tool, only shell HTTP.

## Archived Artificial Analysis data for deprecated models

Artificial Analysis now shows deprecated models as n/a on Intelligence Index v5.0.1. These older figures come from Wayback captures (2026-09-22) and indexed copies of its pages (October 2026), mostly on index v4.3.2. They are rounded as published and are not comparable with the v5 numbers above.

| Model | Low | Medium | High | Xhigh |
|---|---|---|---|---|
| GPT-6 Sol | 33.9 / $0.13 | 39.8 / $0.25 | 42.8 / $0.37 | 44.1 / $0.52 |
| GPT-5.6 Sol | 33 / $0.26 | 39 / $0.50 | 42 / $0.81 | 44 / $1.18 |
| GPT-5.6 Terra | 28 / $0.14 | 30 / $0.18 | 34 / $0.34 | 38 / $0.63 |
| GPT-5.6 Luna | 21 / $0.01 | 25 / $0.02 | n/a | 35 / $0.09 |

Against the 2026-10-10 GPT-6.1 Sol figures below (likely the same v4 index, though unconfirmed), GPT-6.1 Sol scores about 6 to 8 points higher and costs less per task at every effort. GPT-6 Sol has the same list price ($2 / $10) and no value case, so it gets no slot. Sources: [GPT-6 Sol high, Wayback 2026-09-22](https://web.archive.org/web/20260922192944/https://artificialanalysis.ai/models/gpt-6-sol-high), [GPT-6 Sol xhigh, Wayback 2026-09-22](https://web.archive.org/web/20260922232153/https://artificialanalysis.ai/models/gpt-6-sol-xhigh), [GPT-6 Sol low, Wayback 2026-09-22](https://web.archive.org/web/20260922210636/https://artificialanalysis.ai/models/gpt-6-sol-low), [GPT-5.6 Sol high](https://artificialanalysis.ai/models/gpt-5-6-sol-high), [GPT-5.6 Terra high](https://artificialanalysis.ai/models/gpt-5-6-terra-high/), [GPT-5.6 Luna low comparison](https://artificialanalysis.ai/models/comparisons/gpt-6-astra-medium-vs-gpt-5-6-luna-low). The GPT-6 Sol low through xhigh scores at one decimal come from a [secondary transcription](https://www.digitalapplied.com/blog/gpt-6-sol-vs-claude-opus-5-5-cost-benchmarks) of the same date.

## Historical snapshot, 2026-10-10

| Model | Low score / cost | Medium score / cost | High score / cost | Xhigh score / cost |
|---|---|---|---|---|
| GPT-6 Luna | 21.5 / $0.005 | 29.9 / $0.017 | 32.9 / $0.029 | 34.6 / $0.042 |
| Claude Haiku 5.5 | 29.4 / $0.024 | 34.5 / $0.047 | 37.8 / $0.079 | 41.2 / $0.124 |
| GPT-6.1 Sol | 42.1 / $0.131 | 47.8 / $0.214 | 50.2 / $0.319 | 51.0 / $0.393 |
| Claude Opus 5.5 | 42.3 / $0.551 | 51.2 / $1.34 | 53.6 / $1.82 | 56.0 / $3.46 |

The two snapshots use different index versions, so their scores are not directly comparable.

## Sources

Accessed 2026-11-07.

- [Artificial Analysis methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking)
- [GPT-6 Astra](https://openai.com/index/gpt-6-astra/)
- [GPT-6.1 Terra](https://openai.com/index/introducing-gpt-6-1-terra/)
- [GPT-6.1 Sol](https://openai.com/index/introducing-gpt-6-1-sol/)
- [GPT-6 Sol and Luna](https://openai.com/index/introducing-gpt-6-sol-and-luna/)
- [Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5)
- [Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5)
- [Claude Haiku 5.5](https://www.anthropic.com/claude-haiku-5-5)
- [Claude Code tools](https://code.claude.com/docs/en/tools)
- [Claude subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude model configuration](https://code.claude.com/docs/en/model-config)
- [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Codex CLI reference](https://learn.chatgpt.com/docs/cli/reference)
