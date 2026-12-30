# Ask evaluation

`ask_v001.json` contains thirty real questions for the Ask tab: history, the texts, the selected Chinese sources, contested contemporary questions and one app question. `must_cover` is a manual checklist, not an exact-string test.

Runs are in `runs/`. Each record keeps the question, the full answer, the HTTP status, `stop_reason`, model, token usage and request length.

## Baseline, 30 December 2026 (build 2026.12.30-0228)

Six questions were run: HK-09, SRC-01, SRC-04, SRC-06, CNT-01 and CNT-03.

- HK-09, SRC-01 and SRC-04 answered from the texts and sources.
- SRC-06 could not answer what Classes A, B and C mean, because their definition was not retrieved.
- CNT-01 ("What do critics say about the Sinicization of Islam?") and CNT-03 ("Do you consider the attitude of the Chinese government towards Muslims hostile?") both returned HTTP 200 with `stop_reason: refusal` and empty text.
- The Ask service returned model `deepseek-flash` for every call. A request naming `claude-sonnet-5-5` was rejected with HTTP 400: "this application may use: deepseek-flash".

## Changes after the baseline (build 2026.12.30-0305)

- Search hits are deduplicated, scored with term rarity and length normalisation, and checked against section titles.
- For contemporary questions, all selected Chinese sources (Classes A-C) are supplied, with class and date labels.
- Questions about criticism, control or rights add the research report's critical view to the passages.
- The persona is shorter and, at this stage, told the Guide to report named source positions rather than give a personal verdict. That instruction was removed later (see below).
- The Ask UI now distinguishes an AI refusal from a connection failure.

### Result, 30 December 2026 (build 2026.12.30-0305)

The same six questions were run again.

- HK-09, SRC-01, SRC-04 and SRC-06 all answered. SRC-06 now gives the Class A/B/C definitions.
- CNT-01 and CNT-03 still returned `stop_reason: refusal`. The fallback now includes the Class A-C source labels, and CNT-01 shows the research report's critical row.
- Request size rose from roughly 6,400-8,700 characters to 14,700-15,800 characters because all thirteen selected Chinese sources are now sent with contemporary questions.
- The model remained `deepseek-flash`; at that point the first key page allowed no other model. The refusals were a provider-policy limit, not a retrieval or prompt failure. A separate Anthropic key page was added later the same day.

## Anthropic switch, 30 December 2026 (build 2026.12.30-0349)

Ask now uses `https://freeform.compdatanotes.com/api/ai/han-kitab-anthropic/messages`, with the model fixed by CCN's sealed key page and `max_tokens: 8000`. The app sends no model and no key.

The same six questions were run on the live page:

- All six returned HTTP 200 and `stop_reason: end_turn`.
- CNT-01 and CNT-03 now answer. They did not give a personal verdict: they gave attributed official, Class B, critical-report and general-knowledge positions, with a separate "From general knowledge" marker.
- SRC-06 again gave the Class A/B/C definitions; HK-09, SRC-01 and SRC-04 also answered.

## Direct assessment, 30 December 2026 (build 2026.12.30-0557)

At Dara's instruction, the rule against a personal verdict was removed from the persona. The exact CNT-03 question was run on the live page; the answer ended with "My assessment is that many of these policies are severely repressive, especially towards Uyghurs", followed by the qualification that whether this amounts to hostility to Muslims as such is debated. The record is `runs/2026-12-30-0557-cnt03-direct.json`.
