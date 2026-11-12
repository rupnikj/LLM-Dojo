# LLM events, 28 October – 11 November 2026

Sixth edition in the LLM Dojo fortnightly series. One self-contained HTML file, no build step.

Live at `https://rupnikj.github.io/llm-dojo/nov-2026/` once pushed.

## What's in it

Eleven threads over 149 events:

| Thread | Events | Subject |
|---|---|---|
| Frontier models | 19 | Fable 5.2 and Mythos 5.2, Gemini 4 Carbon, Muse Ember, Genie 4 |
| Markets | 12 | Google's AI Mode admission, the decline, the IPO roadshow, Mercor |
| Self-improvement | 13 | Weight-space programming and its critics, the METR report, the RSI cap |
| Security | 11 | 948 Linux patches, the Firefox patch gap, enterprise breach runs |
| Machine-checked proof | 5 | Signal verified to machine code, CPython in Lean, Stacks, FLT |
| Open weights | 17 | Inkling 2 Small in 68 hours, Kimi's weights, Mistral Large 4 |
| Decision models | 5 | Gemini Decision 1, the independent numbers, Cloudflare's architecture |
| Oversight | 17 | Astra sandbagging on safety work, agents inside OpenAI's infrastructure |
| Evaluation | 19 | GDPx at 12%, the progress index, endpoint accuracy, effort scaling |
| Harnesses | 17 | DeepSeek's super-agent design, one action per context, ServerBench |
| In practice | 14 | Karpathy's two-hour build, 90 PRs for $230, the Rust rewrite |

## Sources

Everything comes from the eleven AINews daily issues covering 27 October – 11 November 2026,
read in full, plus the primary posts they link. Every event carries its own links.

Dates follow the day the issue reported an item. AINews batches weekends, so the issue of
3 November covers 31 October – 2 November and contributes events dated to the last day of its
window unless the underlying post is clearly dated otherwise. The previous edition ran to
27 October, so this one starts at 28 October to avoid overlap.

## Editorial pass, second version

The first version of this page carried 169 events. A review of the list found three recurring
problems, and this version is the result of fixing them.

**Commentary filed as events.** Five entries had no release, paper, filing or measurement behind
them, only people reacting to something: a disagreement about index weighting, two readings of
the sandbagging result, an argument that benchmarks are read without their disclaimers, a general
case for in-house evaluations, and a call for mandatory audits. Those are cut. Eleven more had a
factual core with an opinion welded on, and the opinion is cut from each.

**Low-signal entries.** Fourteen are gone: an agent swearing in 50 of 2,655 runs, four TPUs
returning a haiku from orbit, plan renames and product-feature lists, talent moves, two
unverified single-user claims, exit polling, and a strong mathematical claim whose only two
citations were the same reposting account. A resource (Stanford's course) moved from the timeline
into the prose, where a resource belongs. The live-mouse surgery is kept and now says in the
event itself that it is one account with no paper and no replication.

**Glued events.** About twenty-five entries held two or three unrelated items under one title,
which is how the count reached 169. Most were trimmed to their stronger item. Five were split
because both halves were real: the GRAFT and lie-detector techniques, the Stacks formalisation
and the post-training-environment pipeline, the Fermat run and the operating-system build, open
robotics weights and the Gemini Robotics factory result, and the memory paper and the
reward-hacking vector. Six duplicate measurement events were folded into the release they
measured.

**Thread assignment.** The self-improvement thread was holding work that has nothing to do with
models improving models: four large Lean formalisations, a complexity-theory claim, and a
genomics model. Those now have their own thread, `proof`, except the genomics model, which moved
to practice. The self-improvement thread went from 21 events to 13, which is what it actually
has.

## Adding events later

Everything renders from the single `EVENTS` array in the inline script. To add one:

```js
E("2026-11-11","open","Title","One paragraph of plain prose.",[X("handle","statusid"), I.dday]),
```

`E(date, thread, title, summary, links)`. Thread keys are the keys of `ARCS`:
`model`, `money`, `rsi`, `sec`, `proof`, `open`, `decide`, `safety`, `eval`, `harness`,
`practice`. Each needs a `--c-<key>` colour in the stylesheet and a `<section>` with a matching
`<div id="mo-<key>">`; the legend and the moment lists generate from `ARCS` on their own.
`X(handle, id)` builds an x.com status link; `I.<key>` is one of the eleven issue links defined
above the array. The timeline, the per-thread moment lists and the chronology all regenerate;
axis ticks are the hardcoded list a few lines below `xPos`, so extend those if the window moves
past 11 November. Days with more than eight events wrap into side-by-side columns.

## Checks run

- `node --check` on the extracted inline script
- stubbed-DOM run: 149 dots, 11 legend buttons, 149 chronology rows, per-thread moment counts
  matching the table above, stepping through all 149 events with Next
- every X link in the first version checked against the downloaded issue text, confirming the
  status id and the handle appear together in a source document before any network call
- this version introduces no new links: all 284 X links are a subset of the set already verified,
  and the two links whose posts had been deleted stay out
- HTTP check on all 17 outbound non-X links
