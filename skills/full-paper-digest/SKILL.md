---
name: full-paper-digest
description: Use before writing or editing any Field Notes piece that cites a behavioural science or economics paper. Trigger whenever a principle, Science Behind entry, experiment, field session, live session, special report, or natural-experiment breakdown names a study. Requires reading the full primary paper, not the abstract, a secondary summary, or a Drive filename, then reflecting the paper's actual design, numbers, caveats, and salient quotes in the piece.
---

# Full Paper Digest

## Why this exists

On 2026-12-27 the owner asked that every article and reference on this site be checked against the full behavioural science and economics papers Grok Bot had saved from the UTS library to Google Drive. The live site still carried abstract-only quotes, paraphrase tags, and sourcing notes saying the full text sat behind network restrictions. A first pass against those PDFs found the gap was real: several pieces had never been checked against the paper body, one Drive file was the wrong paper under the right filename, and at least one live number did not match the paper it cited.

This skill is the standing research bar for all future site work. Load it before writing or editing any cited piece. The content-type skills still own structure and voice. This skill owns whether the research underneath is actually understood.

## Where the papers live

Primary archive: Google Drive folder **grantburrow.com papers**

`https://drive.google.com/drive/folders/1J3Vn4LrnVHVOUgFLl1d2xpSW0kM--eom`

Each file is named `{Site piece} - {Author} ({Year}) {Short title}.pdf`.

Find a paper through the organised index, not by scrolling the flat Drive list:

- Drive start folder: `00 Start here`
- Drive index: `00 Start here: find a cited paper`
- Repo catalog: `references/catalog.md`, `references/catalog.json`
- Local search page: `references/find-a-paper.html`

The index groups papers the same way the site does: Principles by the six categories, then Field Sessions, Experiments, and Reading the Research.

Do not commit those PDFs into this public repo. They are working copies for reading and fact-checking. If a needed paper is missing from Drive, get a complete full-text copy from the author's page, a university mirror, NBER, or another lawful full-text host, read that, and say so. Never treat a JSTOR cover sheet, a one-page scan, or a mismatched PDF as the paper. Known wrong filenames, including the CHECC Drive file, Watts (2018), Logg (2019), Lee (2025), and Lewis (2015), are listed in `references/catalog.md` with the replacement copy to open instead.

## The rule

Before drafting or revising any cited claim:

1. Open the full paper, not the abstract, not a blog write-up, not a previous site paraphrase.
2. Confirm the PDF is the paper the filename claims. Check the title page, authors, year, and first page of the article body. A matching filename is not evidence.
3. Read the design, the sample, the actual results tables or reported numbers, the authors' own caveats, and the discussion. Abstracts omit the numbers and the limits that usually matter.
4. Write the piece from that reading. Salient quotes come from the paper body whenever the body has a clearer sentence than the abstract.
5. Tag honestly:
   - `Verbatim` for a sentence copied from the paper body.
   - `Verbatim (abstract)` only when the abstract is the exact source of that sentence, and only after the body has been read.
   - `Paraphrased` for a summary in the site's own words.
6. If the full paper still cannot be read, say so in the piece. Do not invent a quote, a sample size, or a percentage.

A finding that survives only because nobody opened the PDF is not finished.

## What "understood" means on the page

A piece that has digested the paper can answer all of these from the paper itself:

- What did participants actually do?
- Who was in the sample, and what was held constant?
- What number did the paper report, with the paper's own denominator?
- What did the authors say the result does not show?
- Which later replication, boundary condition, or failed extension changes how far the finding travels?

If a sentence on the site cannot be pointed back to a page in the paper, it is not ready.

## Failure mode: trusting the filename, the abstract, or the last site paraphrase

**What happened.** The Drive file named `Smart Defaults (Save More Tomorrow) - Thaler (2004) Save More Tomorrow Using Behavioral Economics to Increase Employee Saving.pdf` was not that paper. Its PDF metadata title was an unrelated demographic-transition manuscript. The live Smart Defaults write-up, written while the full paper was treated as unreachable, then misstated the paper's own arithmetic: it treated 162 as the number of employees offered the plan, when 162 was the number who joined, out of 207 who had refused the consultant's recommended rate. It also said 78% of joiners were still enrolled at the fourth raise. The paper says 80%. Those errors survived because the abstract's 78% join rate and 3.5% to 13.6% savings rise were close enough to look checked.

**The check.** For every cited paper, open the PDF and read the first page of the article, not the filename. Then recompute every number the site states against the paper's own table or sentence, including the denominator. A percentage copied from memory of a previous draft is not a check.

**The fix, in practice.** Replace the unread-paper sourcing note with quotes and figures taken from the paper. Correct any denominator or retention figure that the full text contradicts. If the Drive file is the wrong paper, do not cite it. Find the real full text, read that, and record the Drive gap so the next session does not trust the filename again.

## Failure mode: quoting the abstract after the body is available

**What happened.** The old principle-article bar allowed `Verbatim (abstract)` whenever the abstract was reachable and the body was not. That was an honest fallback. Once the Drive archive exists, leaving a piece on abstract quotes means the body was never used. Abstracts routinely drop the design detail, the losing condition, and the authors' own limit on the claim.

**The check.** If the full paper is readable, every load-bearing finding should be either a body quote or a paraphrase that could only have been written after reading the body. An abstract quote can stay as a second finding only when it is still the cleanest sentence for that claim.

**The fix, in practice.** Pull two or three salient sentences from the results or discussion, not only the abstract's topic sentence. Keep the site's existing excerpt tags so a reader can see what is quoted and what is summarised.

## Quotes: what counts as salient

A salient quote is a sentence a careful reader would underline:

- the paper's own statement of the finding, with the number if the sentence carries it
- the design move that makes the result interpretable
- the authors' own caveat, when the caveat is part of the finding

Do not quote a methods boilerplate sentence, a literature-review aside, or a sentence the site has already paraphrased more clearly, unless the paper's wording is the point. Short quotes. Exact wording. No stitched clauses presented as one sentence.

## Checks before calling a cited piece finished

- The full paper was opened and identified as the right paper.
- Every number on the page matches the paper, including n, percentages, and the group those percentages belong to.
- At least one salient body quote is present wherever the paper's wording is clearer than a paraphrase.
- Caveats on the page are caveats the paper or a later cited replication actually supports.
- Any remaining unread source is disclosed in plain language.
- No PDF from the Drive archive has been committed to the repo.
- `authentic-voice` still runs on the new prose. Citation honesty is not a licence for AI cadence.

## Other skills that must load this one

`behavioural-principle-article`, `science-behind-article`, `experiment-blueprint`, `field-session`, `live-interactive-session`, `special-report`, `natural-experiment-breakdown`, and `principle-mechanism-diagram` all cite papers. Load this skill with them, every time, before drafting.
