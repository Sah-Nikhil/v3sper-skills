# Benchmark context

Read this file when revisiting the routing table or comparing models. The numbers are dated observations, not routing rules, task success rates, or subscription quota estimates.

Retention: keep the current snapshot and at most one previous snapshot. When adding a new snapshot, delete the oldest so that only one historical snapshot remains, and cut the historical one down to its main table.

## Slopalytics snapshot, 2026-12-05

Values were read from the site's versioned data bundle (`/assets/index-Cc7QKlW_.js`) at [slopalytics.com](https://slopalytics.com/?frontier=true). The page renders its data with JavaScript, so read the bundle named in the page's HTML, not the page. "Score" is the Artificial Analysis Intelligence Index; "coding" is its coding-only index. Cost is API-equivalent dollars per benchmark task. Time is seconds per benchmark task. The bundle also re-measured older models, so their speeds differ from the 2026-11-07 snapshot.

Changes since 2026-11-07: GPT-6.2 Sol and GPT-6.2 Astra (released 2026-11-17) replace GPT-6.1 Sol and GPT-6 Astra, which the bundle now marks deprecated. Claude Fable 5.2 (2026-11-09), Gemini 4 Hydrogen (2026-11-12), and Gemini 4 Neon (2026-11-18) are new. Terra, Luna, Opus, Sonnet, and Haiku are unchanged. The T3 catalog lists `gpt-6.2-sol` and `gpt-6.2-astra` under Codex. Neon appears only under OpenCode as `google/gemini-4-neon` (effort option `variant`), which bills `GEMINI_API_KEY` and so does not count as available; T3's Antigravity provider, which runs on the Google AI Pro plan, lists only `gemini-4-hydrogen` (effort option `thought_level`), although Google's pricing page lists Neon on AI Pro.

| Model | Effort | Score | Cost/task | Coding | Coding cost | Output tok/s | Time/task |
|---|---|---:|---:|---:|---:|---:|---:|
| GPT-6.2 Astra | low | 45.7 | $0.662 | 40.0 | $0.803 | 48 | 108 s |
| GPT-6.2 Astra | medium | 57.0 | $1.62 | 51.4 | $1.85 | 49 | 270 s |
| GPT-6.2 Astra | high | 60.1 | $2.07 | 52.3 | $2.85 | 50 | 356 s |
| GPT-6.2 Astra | xhigh | 61.6 | $2.52 | 55.0 | $3.40 | 50 | 444 s |
| GPT-6.2 Astra | max | 62.1 | $4.00 | 52.9 | $5.38 | 50 | 821 s |
| GPT-6.2 Sol | low | 40.6 | $0.184 | 34.0 | $0.274 | 65 | 92 s |
| GPT-6.2 Sol | medium | 52.7 | $0.406 | 47.3 | $0.546 | 70 | 195 s |
| GPT-6.2 Sol | high | 54.9 | $0.564 | 47.6 | $0.703 | 73 | 275 s |
| GPT-6.2 Sol | xhigh | 55.7 | $0.648 | 48.1 | $0.854 | 76 | 321 s |
| GPT-6.2 Sol | max | 57.3 | $1.01 | 50.7 | $1.30 | 79 | 512 s |
| GPT-6.1 Sol (deprecated) | high | 50.3 | $0.591 | 42.6 | $0.709 | 51 | 447 s |
| GPT-6.1 Terra | low | 29.4 | $0.071 | 20.8 | $0.107 | 59 | 75 s |
| GPT-6.1 Terra | medium | 38.2 | $0.169 | 33.7 | $0.265 | 62 | 175 s |
| GPT-6.1 Terra | high | 42.4 | $0.259 | 39.2 | $0.410 | 64 | 260 s |
| GPT-6.1 Terra | xhigh | 45.3 | $0.401 | 40.7 | $0.605 | 65 | 405 s |
| GPT-6.1 Terra | max | 51.3 | $0.961 | 47.6 | $1.37 | 68 | 885 s |
| GPT-6 Luna | low | 9.7 | $0.005 | 1.3 | $0.007 | 87 | 38 s |
| GPT-6 Luna | medium | 18.5 | $0.042 | 8.7 | $0.060 | 95 | 209 s |
| GPT-6 Luna | high | 21.4 | $0.073 | 13.0 | $0.099 | 93 | 351 s |
| GPT-6 Luna | xhigh | 23.5 | $0.104 | 14.3 | $0.145 | 99 | 442 s |
| GPT-6 Luna | max | 27.9 | $0.152 | 20.2 | $0.200 | 103 | 728 s |
| Gemini 4 Neon | low | 44.1 | $0.745 | 29.3 | $1.08 | 97 | 224 s |
| Gemini 4 Neon | medium | 54.9 | $1.90 | 44.0 | $2.62 | 101 | 496 s |
| Gemini 4 Neon | high | 59.6 | $3.74 | 50.6 | $4.92 | 101 | 889 s |
| Gemini 4 Neon | xhigh | 61.4 | $6.44 | 52.1 | $7.87 | 110 | 1289 s |
| Gemini 4 Hydrogen | low | 26.9 | $0.292 | 8.2 | $0.490 | 155 | 91 s |
| Gemini 4 Hydrogen | medium | 41.2 | $0.798 | 30.6 | $1.21 | 160 | 246 s |
| Gemini 4 Hydrogen | high | 50.8 | $1.87 | 43.4 | $2.67 | 164 | 517 s |
| Gemini 4 Hydrogen | xhigh | 53.9 | $3.16 | 44.8 | $4.14 | 168 | 920 s |
| Claude Fable 5.2 | low | 53.9 | $3.10 | 44.9 | $3.01 | 111 | 324 s |
| Claude Fable 5.2 | medium | 56.4 | $3.80 | 46.8 | $3.71 | 112 | 385 s |
| Claude Fable 5.2 | high | 61.8 | $9.08 | 53.3 | $11.17 | 109 | 894 s |
| Claude Fable 5.2 | xhigh | 62.2 | $14.83 | 53.2 | $21.17 | 112 | 1448 s |
| Claude Fable 5.2 | max | 64.6 | $26.54 | 53.1 | $38.66 | 111 | 2470 s |
| Claude Opus 5.5 | low | 34.8 | $0.976 | 22.0 | $1.21 | 104 | 184 s |
| Claude Opus 5.5 | medium | 48.2 | $2.45 | 40.9 | $2.64 | 106 | 412 s |
| Claude Opus 5.5 | high | 51.8 | $3.46 | 44.2 | $3.54 | 107 | 559 s |
| Claude Opus 5.5 | xhigh | 57.4 | $6.05 | 50.1 | $7.41 | 108 | 955 s |
| Claude Opus 5.5 | max | 59.1 | $10.04 | 51.7 | $13.32 | 117 | 1478 s |
| Claude Sonnet 5.5 | low | 25.6 | $0.511 | 12.6 | $0.664 | 134 | 155 s |
| Claude Sonnet 5.5 | medium | 30.8 | $0.781 | 18.5 | $0.825 | 137 | 224 s |
| Claude Sonnet 5.5 | high | 41.5 | $1.64 | 33.0 | $1.33 | 137 | 426 s |
| Claude Sonnet 5.5 | xhigh | 49.9 | $4.09 | 44.2 | $4.06 | 142 | 860 s |
| Claude Sonnet 5.5 | max | 54.5 | $10.02 | 50.5 | $11.99 | 147 | 1935 s |
| Claude Haiku 5.5 | low | 18.6 | $0.044 | 9.9 | $0.071 | 213 | 132 s |
| Claude Haiku 5.5 | medium | 24.6 | $0.092 | 15.7 | $0.123 | 223 | 239 s |
| Claude Haiku 5.5 | high | 29.9 | $0.159 | 22.6 | $0.217 | 226 | 389 s |
| Claude Haiku 5.5 | xhigh | 34.6 | $0.248 | 29.7 | $0.338 | 237 | 576 s |
| Claude Haiku 5.5 | max | 36.5 | $0.411 | 34.1 | $0.537 | 255 | 886 s |

List prices per million input and output tokens: GPT-6.2 Astra $8 / $40, GPT-6.2 Sol $2 / $10, Gemini 4 Neon $3 / $15, Gemini 4 Hydrogen $1.50 / $7.50, Claude Fable 5.2 $8 / $40, Claude Opus 5.5 $4 / $20, Claude Sonnet 5.5 $2 / $10, GPT-6.1 Terra $1 / $5, GPT-6 Luna and Claude Haiku 5.5 $0.10 / $0.50. The table includes max effort so the frontiers below can be reproduced; the skill does not route to max by default. The deprecated GPT-6.1 Sol high row is kept for comparison.

### Pareto frontier

A point is on the frontier when no cheaper point scores at least as high. Computed over non-deprecated models at low through max effort.

- Overall index, Claude, OpenAI, and Neon: Luna low and medium, Haiku low and high, Terra low through xhigh, GPT-6.2 Sol low through max, GPT-6.2 Astra high through max, Fable 5.2 xhigh and max. Opus 5.5 and Neon are not on it; GPT-6.2 Sol or Astra beats each of their points on both score and cost.
- Coding index, same set: Luna low through high, Haiku low and high, Terra low through high, GPT-6.2 Sol low through max, then GPT-6.2 Astra medium through xhigh.
- The two code models (Neon and Opus 5.5), overall index: Neon low through xhigh; no Opus point is on it. Coding index: Neon low, Neon medium, Opus high, Neon high, Neon xhigh. Opus high holds its coding point by 0.2 (44.2 against Neon medium's 44.0) for 35 percent more coding cost ($3.54 against $2.62). Neon high slightly exceeds Opus xhigh on coding (50.6 against 50.1) at two thirds of its coding cost.
- Wider benchmark comparison (all Claude models plus Neon, not a routing set): Haiku low through max, Neon low through xhigh, and Fable 5.2 high and above on the overall index; on coding, Fable 5.2 low (44.9 for $3.01) also beats Opus high.

### What the snapshot supports

- GPT-6.2 Sol medium is the knee of the Codex curve: 52.7 for $0.406, up 12.1 points from Sol low ($0.184) for $0.222 more. Sol high ($0.564) adds 2.2 points overall for 39 percent more overall cost, and 0.3 coding points for 29 percent more coding cost. Sol medium also beats the retired GPT-6.1 Sol high (50.3 for $0.591) on both axes, so the default review and research effort drops from high to medium.
- GPT-6.2 Astra high (60.1 for $2.07) costs less than GPT-6 Astra high did ($3.24) and scores 5.3 points more. Astra medium (57.0 for $1.62) is off the overall frontier because Sol max (57.3 for $1.01) beats it, so the riskiest work uses Astra high.
- Terra remains on the frontier at every effort from low to xhigh and keeps browser, desktop, and docs work, which the index does not measure. GPT-6.2 Sol low (40.6 for $0.18) costs about what Terra medium does and scores 2.4 points more, so it takes narrow documentation lookups.
- Of the two code models, Neon gives more score per dollar at every capability level code work needs. Neon high scores 59.6 overall and 50.6 on coding for $3.74 a task, against Opus high's 51.8 and 44.2 for $3.46 (Neon costs 39 percent more on coding tasks). It slightly exceeds Opus xhigh's coding score (50.1) at two thirds of its coding cost, and Neon medium nearly matches Opus high's (44.0 against 44.2) at three quarters of it. Neon xhigh adds 1.5 coding points for 60 percent more cost. Neon is slower per task (889 s against 559 s at high).
- Claude Fable 5.2 tops the overall index (64.6 at max) but costs $9 to $27 a task at high effort and above. It has no routine slot.
- Luna and Haiku are unchanged: Luna medium and Haiku low still cost about the same at the same score.

## Historical snapshot, 2026-11-07

Superseded by the 2026-12-05 snapshot above and kept as the one historical snapshot. GPT-6.1 Sol and GPT-6 Astra are now deprecated; ADR 0003 records the routing this snapshot supported.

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

## Page fetch trial, 2026-11-07

This is an operational finding behind the native page-fetch rule, not a benchmark snapshot, so the retention rule does not apply to it. Both agents were asked to extract the chart data from the 2026-11-07 chart URL above.

| Route | Wall time | Result |
|---|---|---|
| Claude Code `web-fetch` agent | 7.7 s, about 6k tokens | Empty shell; reported the JavaScript rendering cause correctly. |
| T3 child, `gpt-6-luna` low | about 27 s plus child startup | Empty shell; found the bundle path but did not read it; misread `hide-reasoning` as the efforts shown. |
| T3 child, `gpt-6-sol` high | longer research run | Retrieved the bundle over HTTP and extracted every point. |

Tool access decided this task more than model choice. Claude Code WebFetch does not run scripts, and the Codex child had no fetch tool, only shell HTTP.

## Sources

Accessed 2026-11-07. Slopalytics and the T3 catalog rechecked 2026-12-05.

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
