---
name: behavioural-principle-article
description: Use this skill whenever the user asks to write an article, case study, research write-up, or explainer for a behavioural economics principle or cognitive bias, for the Field Notes project or any similar site. Trigger on phrasing like "write an article about anchoring", "case study for [principle]", "cover [bias] the way we did the others", "research write-up on [effect]", "do a Field Notes piece on X", or any request to document a behavioural-economics principle in depth. Always use this skill for that task rather than improvising a different structure. The output must match the established Field Notes case-study format every time, so the site reads as one consistent body of work.
---

# Behavioural Principle Article

## Why this exists

Field Notes is built on a promise: real examples, honestly sourced, no theory dumped without payoff. The first five case studies (Anchoring, Sludge, Zero Price Effect, Decoy Effect, Operational Transparency) set a structure that delivers on that promise. Every future principle article needs to hit the same shape, or the site starts reading like several different writers instead of one considered voice, and worse, it risks citing something inaccurately, which is exactly the kind of sloppiness this site is positioned against.

Load `full-paper-digest` before writing a word. The seminal paper has to be read in full. An abstract, a textbook retelling, or a previous site paraphrase is not enough.

## The structure, always these seven sections, in this order

1. **The principle.** One or two plain-language sentences. No jargon a first-time reader would need to look up.
2. **The psychology.** The actual cognitive mechanism causing the effect, not a restatement of what it is. Answer why the brain does this, not what happens.
3. **Where it causes errors.** A concrete way this leads people to worse judgments, ideally with a real example (a company, a product, a situation), not an abstract hypothetical.
4. **Where it can help.** The ethical or decision-improving use of the same mechanism. This section matters for tone: Field Notes teaches people to recognise manipulation, not to deploy it on others. Never let this section read as a playbook for exploiting users. If a principle genuinely has no benign use, say that honestly rather than forcing one.
5. **The study.** The real primary academic source: author(s), year, title, journal, volume/pages, and a working link. Prefer the original foundational paper over a popular retelling. If the commonly-cited example people know (like Ariely's Economist-subscription demo) is not itself a peer-reviewed study, say so plainly and label it an illustrative case, not research.
6. **Methodology critique.** One genuine strength and one genuine weakness of the study's design. Engage with the actual method (sample size and composition, lab vs field, what was held constant, replication concerns), not generic hedging like "more research is needed."
7. **2-3 key findings, each explicitly tagged.** `Verbatim` when the sentence is copied from the paper body, `Verbatim (abstract)` only when that sentence is quoted from the abstract after the body has been read, or `Paraphrased` for a summary in the site's own words. Never let a paraphrase read like a direct quote.

On the live Principles page this content sits inside the established accordion: summary, illustration, mechanism note, article blocks, study card, excerpts, also-notes. Match the surrounding entries in `mockup/principles.html`. Do not invent a new layout.

## Research discipline: do this before writing a word

Citation details (names, years, journal, page numbers, the exact finding) have to be right, because this is a site whose entire value proposition is "we did the work you didn't." Don't write from memory alone.

- Load `full-paper-digest` and read the full primary paper. The Drive archive is `grantburrow.com papers`. Confirm the PDF is the paper it claims to be.
- Use WebSearch to verify the citation if the Drive file is missing, mismatched, or only a cover sheet. If a well-known popular version of a finding exists, search specifically for the underlying academic paper and cite that instead of the popularisation. If no peer-reviewed source exists, don't manufacture one; label it as an illustrative case.
- Pull salient quotes from the paper body. Keep `Verbatim (abstract)` only when the abstract sentence is still the right quote after the body has been read.
- If a real-world corroborating example beyond the core study is worth including, put it in an "Also worth citing" aside, clearly separated from the primary academic source.
- If the full paper still cannot be read, say so in the study card. Do not invent a quote.

## Output format

The seven sections above are the content contract. They hold regardless of where the output is going.

**When producing HTML for the Field Notes site itself**, reuse its existing design tokens rather than inventing new styling. Grep `mockup/styles.css` for the live `:root` values before hardcoding any hex. `CLAUDE.md` requires that check.

Georgia (or the system serif stack) for headings, system sans for body text, matching the site's established editorial, restrained voice.

## A note on voice

Field Notes' whole angle is practical application over theory-dumping. Keep that in the prose: name the real company, the real product, the real screen. Avoid textbook throat-clearing. Say what the study actually did and what it actually found. Run `authentic-voice` before calling the piece finished. No em dashes, per `CLAUDE.md`.

## Other live-page rules this skill still owns

- Every `.salient-question` needs exactly one `<mark>` phrase. The same rule applies anywhere that component is reused.
- `.article-block` paragraphs split past about 110-120 words, and every paragraph carries 1-2 bolded load-bearing phrases.
- Mechanism diagrams illustrate the seminal cited paper, not a later site experiment. See `principle-mechanism-diagram`.
- New principles need an `apply-data.js` entry so predictive search can find them. See `CLAUDE.md`.
