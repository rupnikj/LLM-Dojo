# LLM events, 12–25 November 2026

Seventh edition in the LLM Dojo fortnightly series. One self-contained HTML file, no build step.

Live at `https://rupnikj.github.io/llm-dojo/nov2-2026/` once pushed.

## What's in it

Ten threads over 101 events:

| Thread | Events | Subject |
|---|---|---|
| Mathematics | 12 | The Riemann claim written with Claude, VP ≠ VNP from two labs, the 9/4 exponent |
| Frontier models | 10 | Gemini 4 Hydrogen and Neon, GPT-6.2 Astra and Sol, Qwen4-Max |
| Industry and compute | 9 | Anthropic's listing, Huang's resignation and return, export controls |
| Pacing and self-improvement | 9 | OpenAI's pretraining loss curve, METR's time horizons |
| Oversight and security | 11 | Epoch's incident report, Anthropic's sandbox study, canary strings |
| Open weights | 9 | Inkling 2 Small, Hy4 and Hy4 Flash, llama.cpp 1.0, small document models |
| Architecture | 9 | Looped transformers, tree-indexed attention, LoRA rank |
| Evaluation | 15 | Epoch's benchmark reviews, harness comparisons, the adapter bug |
| Harnesses and post-training | 12 | Harness adapters, legal post-training, the thousand-agent chatbot, cache pitfalls |
| In practice | 5 | Chip design, protein design, the agent preprint server |

## Editorial rules for this edition

- An entry is something that happened and can be dated: a release, a paper, a measurement, a filing. Commentary is left out unless it changed what is known.
- One item per entry.
- Figures reported only by the party that produced them are marked as theirs. Claims nobody has confirmed are marked as unconfirmed.
- Not repeated from the previous edition: the 948 kernel bugs, the Messages API rewrite in Rust, ERNIE 5.5 Flash Preview, 4-bit training of Inkling 2.

## Second pass

The first build had 147 events. A review cut 46:

- rumour or hearsay: the reported Goodfire acquisition talks, a 952B European model known only from a forum thread, 17 results claimed on top of the unverified Riemann code, an executive's anecdote about an eleven-minute exploit, a one-line targeting scenario, and a memory method known only from a digest
- old information restated: 4-bit training, another Vera Rubin benchmark, the Anthropic filing (its two new figures moved into the pricing entry)
- announcements with no finding: guidance documents, product betas, pricing and access notices, a protocol anniversary, checkpoint releases, vendor showcases
- single-post paper results nobody has checked: kept two of six
- reception: the GPT-6.2 reviews were dropped and the one measurement moved into the launch entry
- duplicates: the Riemann claim went from five entries to three, the loss curve from four to three, the Hugging Face adapters from three to two, the thousand-agent project from three to two
- Security folded into Oversight

One digest-only result was kept because its paper was found and read: decision models as teachers (arXiv 2611.17167).

## Sources and dates

Everything comes from the ten AINews issues published 13–25 November 2026, read in full, plus the primary sources they link. None of the ten overlaps the previous edition, whose last issue was 12 November.

Dates are no longer the issue date. Each entry is dated by the UTC timestamp encoded in the id of its first cited X post, or by the publication date of its primary source where there is no post.

Three links are not from the issues: the arXiv papers for the 30B pretraining run (2611.10719), the tree-indexed attention method (2610.42112) and decision models as teachers (2611.17167), all found by title and read. The sceptical weight-space paper in Further reading (2611.08070) is also from outside the issues.

## Adding events later

Everything renders from the single `EVENTS` array in the inline script.

```js
E("2026-11-25","open","Title","One paragraph of plain prose.",[X("handle","statusid"), W("Label","https://..."), I.proofs]),
```

Thread keys are the keys of `ARCS`: `math`, `model`, `money`, `rsi`, `safety`, `open`, `arch`, `eval`, `harness`, `practice`. `X(handle, id)` builds an x.com link, `W(label, url)` any other link, and `I.<key>` one of the ten issue links. Axis ticks are the hardcoded list a few lines below `xPos`.

## Checks run

- every X link and every web link checked against the downloaded issue text before any network call: handle and status id must appear together in a source document, and web URLs must appear verbatim
- HTTP check on all 146 distinct X links: all return 200
- HTTP check on the web links: one returned 404 and was removed (a localised Artificial Analysis URL). Nine return 403 to an automated client and could not be confirmed from the build environment: GitHub pages for the OpenAI, Anthropic, Google, Tencent and PrismML repositories, the SEC filing and AP. They are exactly as AINews linked them
- headless browser render: 101 dots, 10 legend buttons, 101 chronology rows, per-thread counts matching the table, all 101 events reachable with Next, no console errors, no horizontal scroll at phone width
- style pass: vocabulary sweep clean; fragments, colon reveals, repeated openers and closing one-liners rewritten by hand
