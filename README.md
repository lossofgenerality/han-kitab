# Han Kitab · 漢克塔布

Chinese Islamic classics, their translations and research, as an installable single-page web app.
Computational Classnotes · © Computational Classnotes · CC BY-NC-SA 4.0

**Open the app:** https://lossofgenerality.github.io/han-kitab/ · **Latest release:** v004 — see [README_v004.md](README_v004.md) and [VERSIONS_v004.md](VERSIONS_v004.md)

**Update of 30 December 2026.** The app now has an **Art** tab with twelve works by **Sū Xīngyī (蘇星漪)**, the **一塵一粟** cover on the home page, the selected Chinese official sources highlighted in **Ask**, and **News** restricted to Chinese and Asian outlets. The v004 notes below describe the base release.

**Ask quality update, 30 December 2026, 03:05 UTC.** Ask now removes duplicate search hits, ranks passages with term rarity and source-class/date weighting, sends the full selected Chinese source set (Classes A–C) with contemporary questions, and keeps the research report's critical view on questions about criticism, control or rights. If the AI declines a question, the app says so and shows matching passages. The 30-question evaluation set is in `evals/ask_v001.json`.

**Ask model update, 30 December 2026, 03:49 UTC.** Ask now calls CCN's Anthropic endpoint at `https://freeform.compdatanotes.com/api/ai/han-kitab-anthropic/messages`; the key and model stay on the sealed CCN key page, the app sends neither, and it asks for 8,000 tokens including thinking. The two contested China questions that the first model refused now answer with attributed sources.

**Ask assessment update, 30 December 2026, 05:57 UTC.** At Dara's word, the Guide's rule against a personal verdict was removed. It now gives its own assessment where the evidence warrants one, while keeping source, class and general-knowledge labels.

| | Latest file |
|---|---|
| App | `index.html` (one fixed address: https://lossofgenerality.github.io/han-kitab/) |
| The Arabian Prophet (Mason 1921), clear text | `texts/ArabianProphet_Mason1921_v001.pdf` · `.md` |
| 天方至聖實錄 (1924), facsimile | `texts/TianfangZhishengShilu_1924_facsimile_v001.pdf` |
| Research report | `docs/HanKitab_Research_v001.pdf` · `.md` |
| Original scans, unchanged | `originals/` |
| Wolfram kernel and logs | `wolfram/` |
