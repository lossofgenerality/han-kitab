# Han Kitab · 漢克塔布 — release v004 (27 December 2026)

© Computational Classnotes · CC BY-NC-SA 4.0 · Justice Node https://justice.compclassnotes.com/

A reader for Chinese Islamic classics, modelled on the Tutu Cat app (one HTML page, a manifest, a service worker
and icons) without the talking head.

## What changed in v004

- The Library and Read now include **Chinese sources on religion and the Han Kitab, 2015–2026: selected passages**, 13 bilingual passages from 11 Chinese texts. The classes are marked: A (government, party/state, CPPCC), B (China Islamic Association) and C (Chinese academic and news).
- Each passage begins with its speaker or body and date. The Guide is told to attribute the passage to that speaker, and not to call it a government statement unless the speaker is a government body.
- The document is in the Search index and in the Guide’s Ask retrieval. The latest text in this selection that names the Han Kitab scholars is the National Religious Affairs Administration article of 16 May 2026; the article does not use the name “Han Kitab” itself.
- The research report remains in the Library and in the Guide. The Ask server, weekly news, texts, gallery and build tooling are otherwise unchanged from v003.

## The app (`index.html`)

One fixed address, always the current app: https://lossofgenerality.github.io/han-kitab/ (no versioned app files).

- **Library** — the Han Kitab texts and the selected Chinese sources.
- **Read** — *The Arabian Prophet* in English, in English + 中文 (the Chinese pages of 天方至聖實錄 beside each chapter,
  opened at the matching juan), or 中文 alone; the 1924 facsimile page by page (◀ ▶, arrow keys, contents by juan);
  the research report; and the selected Chinese sources, Chinese and English. Text size, read aloud with the device's voices, PDF and Markdown links.
- **History** — the history of the Han Kitab and of Sinification, from the research report (sections 1–3, 7, 8).
- **Gallery** — 45 photographs of mosques, tombs, calligraphy, Muslim quarters, markets and food across China (Wikimedia Commons, each with its author and licence; `gallery/CREDITS_v001.md`).
- **Search** — every text at once, English or Chinese, offline.
- **Ask** — questions about the Han Kitab. The app sends the question and the matching passages to CCN's own
  server, which holds the key and writes the answer. No key is held in the app. If the service is unavailable or
  the reader is offline, the matching passages are shown. The answer is written by an AI service; check it against
  the passages. The matching passages now include the selected Chinese sources.
- **Downloads** — the editions and the unchanged original scans.
- **Install** — Chrome/Edge: *Install app*; iPhone/iPad: Share → Add to Home Screen. Works offline once opened
  (PDFs excepted).

## Earlier change — v003

- The Ask tab leaves the Wolfram kernel and calls CCN's own server. The app never holds the key; the server adds it.
- The server chooses the model; the app sends no model name and no key. The reader-facing words name no company
  and no model, and say that an AI service writes the answer.
- The weekly news still comes from HanKitabKernel. The old chat path is no longer called by the app; the old
  Wolfram chat key is an operator's separate item and is not used by the Ask tab.
- The Ask tab shows only the browser's online/offline state, not a server "connecting" state: asking the server
  would cost the reader one of the hour's questions. Errors fall back to the passages; the server's own words are
  never shown.
- The request limits are set by the server-side key page: 200 questions a day for the whole app; 30 an hour and
  100 a day for one visitor; at most 1,500 tokens an answer; 12 messages and 60,000 characters of messages in one
  call. There is no streaming and there are no tools.
- Only pages at the official address are answered by the server. For a local test, a stand-in server can serve
  the build (it substitutes its own `/ask` address for the server address). No key is needed for that test.

## Ask service (since v003)

The app sends `POST https://freeform.compdatanotes.com/api/ai/han-kitab/messages` with
`content-type: application/json`, no key and no `Authorization`, and a body of:

```json
{"max_tokens": 1500,
 "system": "You are the Han Kitab Guide …",
 "messages": [{"role": "user", "content": "Passages: … Question: …"}]}
```

The server adds the key and the model. `max_tokens`, `system`, `messages` and `model` are taken; the app leaves
`model` out. The reply is a `message` whose `content` is a list of text parts; `stop_reason` is `max_tokens` when
the answer was cut. A failed call, a 429 limit and a 5xx fault all fall back to passages.

The Guide's instructions are the app's `PERSONA`; they may be improved without a new key. The persona is sent as
`system` and is not a secret.

## Chinese sources (new in v004)

`docs/ChineseSources_v001.md` gathers thirteen passages from eleven Chinese government, party/state, official-association and academic texts, 2015–2026, in Chinese with English translation. Each passage begins with its speaker or body and date; the source class is the source’s class, not the speaker’s office. The latest text in this selection that names the Han Kitab scholars is the National Religious Affairs Administration article of 16 May 2026; the article does not use the name “Han Kitab” itself. The research report remains in the Library and in the Guide.

## HanKitabKernel (weekly news only)

Deployed at `https://www.wolframcloud.com/obj/ccn2/HanKitabKernel` (set in the config block at the top of the
app). The weekly news still comes from it. Code: `wolfram/HanKitabKernel_v004.wl`, the first version with the news.
Earlier code and test cells: `wolfram/HanKitabKernel_v002.nb` / `.wl`.

The old kernel's chat path is no longer called by the app. Its chat key, read from the private cloud object
`HanKitab/apikey`, is not touched by this release; the operator handles its retirement.

## Cover

The Library opens with a page of Lan Zixi's 天方正學 (1861): the basmala and the letter alif drawn as the human form. The University of Manchester Library, Chinese Crawford 326, CC BY-NC-SA 4.0.

## Texts

| Text | File | Size | Notes |
|---|---|---|---|
| The Arabian Prophet, clear-text edition | `texts/ArabianProphet_Mason1921_v001.pdf` | 8.8 MB | 277 A5 pages, 20 original illustrations, original page numbers kept as [p. N]. Chinese characters the OCR could not read are marked [Chinese]. |
| — Markdown | `texts/ArabianProphet_Mason1921_v001.md` + `texts/plates/` | 566 KB | |
| 天方至聖實錄, 1924 printing, prefaces + juan 1–10 | `texts/TianfangZhishengShilu_1924_facsimile_v001.pdf` | 10.7 MB | The original pages, not a character changed; only specks removed and margins trimmed. Cover and copyright page added. |
| — page images for the app | `texts/zh_pages/page_001.png` … `page_295.png` | | 1000 px wide, black and white |
| Research report | `docs/HanKitab_Research_v001.pdf` · `.md` | 1.2 MB | |
| Chinese sources, 2015–2026 | `docs/ChineseSources_v001.md` | 20,015 bytes | 13 bilingual passages from 11 Chinese texts; classes A–C; each passed with its speaker/body and date. |
| Original scan: The Arabian Prophet | `originals/ArabianProphet_Mason1921_original_scan_cu31924024748232.pdf` | 12.9 MB | Cornell copy, Internet Archive. Public domain. |
| Original scan: 天方至聖實錄 | `originals/TianfangZhishengShilu_1924_original_scan_NLC416-13jh005373-59385.pdf` | 10.2 MB | National Library of China copy, Wikimedia Commons. Public domain. |

## Build

```
python3 tools/make_mason_v001.py      # Mason clear text (needs the original scan as src.pdf)
python3 tools/clean_zh_pages_v001.py  # facsimile page cleaning
python3 tools/make_app.py             # index.html and the service-worker cache name; needs pandoc
python3 tools/make_notebooks_v002.py  # kernel, operations log, development log, scripts notebooks
```

Logs: `wolfram/HanKitabOperationsLog_v002.nb` ((T) rewrites, (DO) runs), `wolfram/HanKitabDevelopmentLog_v002.nb`,
`wolfram/HanKitabScripts_v002.nb`; raw outputs in `records/`. Conventions: `docs/CCN_Acronyms_and_Conventions_v002.md`.

## Credits

Principal Investigator Lucval · Editors Dara, Lucia · Software FreeFormer ·
Agent Kirari-chan (キラリちゃん) · Programming: Hikari Noor Hoshino (星野ヌール).

© Computational Classnotes · CC BY-NC-SA 4.0. The 1724 text, the 1921 translation and the 1924 printing are in the public domain.
