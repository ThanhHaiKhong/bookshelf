# COMPLETION — Operating Systems: Three Easy Pieces (VI/EN companion)

## Wave 2 — full book, all 57 chapters (2026-12-04)

**Claim.** The companion now covers every numbered chapter of OSTEP (1–57): 40 content chapters,
12 dialogue chapters (1, 3, 11, 12, 24, 25, 34, 35, 46, 47, 51, 52) and the Security part
(53–57, by Peter Reiher, present only in the v1.10 online edition).
**Why.** The 22-chapter genesis wave left 18 content chapters, every dialogue and the Security part out;
the user asked for the whole book.
**What.** 35 new pages; cover rebuilt with Intro + Parts I–V (2 + 22 + 10 + 12 + 5 + 6 = 57 cards,
dialogues tagged "Đối thoại / Dialogue"); strict nav chain index → 1 → … → 57 (57 next disabled);
footer scope sentence on the 40 older pages updated from "40 content chapters, omitting dialogues"
to "all 57 chapters (per v1.10)"; shelf card updated 22/22 → 57/57.
**Evidence.** book-fidelity-auditor verdict **PASS**:
- `book-qa`: 58/58 pages ALL CHECKS PASS (cover `--kind cover`, chapters against ch. 13; shelf hub `--kind shelf` PASS).
- Whole-site sweep: 0 dead internal links, 0 dangling anchors, 0 broken cites, 0 refs without an external URL.
- Bilingual: 0 of ~6,400 `en-only` nodes missing `lang="en"`; keys `ostep-lang` / `ostep-reading-mode` / `ostep-theme` on all 58 pages.
- Stale scope text ("22 core", "40 chapters", "omits dialogue", "Security not included"): 0 left.
- Faithfulness spot-check: 36 specifics across 13 newly added pages (1, 3, 9, 17, 25, 41, 48, 52, 53, 54, 55, 56, 57)
  against the source PDFs and live external sources: 0 invented or mis-cited.
**Bound.** Spot-check, not exhaustive: 22 of 58 pages sampled across both waves. Body text follows v1.00
except dialogue/Security pages that exist only as v1.10 PDFs (each says so in a deep-only note and its footer).
Non-blocking: ch. 54 cites NIST SP 800-63B (2017), superseded by SP 800-63-4 (2025-08-01); figures are true
of the cited version. Footer scope sentences on 22 older pages and three in-body asides (ch. 26, 40, 42)
were edited outside the NAV fence by the integration pass; content verified correct. `index.html` is
1218 lines, over the 1000-line `line-budget` cap, because of the 57-card roster.

---

## Wave 1 — genesis, 22 core chapters (2026-12-02)


Book: Remzi H. Arpaci-Dusseau & Andrea C. Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*,
Arpaci-Dusseau Books, Version 1.00 (August 2018). Free per-chapter PDFs: <https://pages.cs.wisc.edu/~remzi/OSTEP/>
Shelf: systems · Wave: genesis + all 22 core chapters (2026-12-02).
Verifier: book-fidelity-auditor (read-only). QA gate: `book-qa`.

**Selection.** 22 of the book's 51 chapters (the 40 content chapters minus 18; no dialogue chapters).
Chapter numbers follow the book. The selection and the grouping (Intro / I Virtualization /
II Concurrency / III Persistence) are this companion's choice, stated in every footer (CHECKLIST B5).

**Edition.** Body text follows the v1.00 source copy (some of its running heads read 1.01). The authors'
online PDFs are now v1.10 (home page, Nov 2023) and, for some chapters, 1.20; where a detail differs,
the body keeps v1.00 and a `deep-only` block names the difference with its source.

| Page | book-qa | Scaffold | Refs (all resolve) | Faithfulness spot-check | Nav state |
|------|---------|----------|--------------------|-------------------------|-----------|
| index.html (cover) | ✅ PASS (`--kind cover`) | ✅ | 2/2 | cover exempt | 22 cards live; mind-map banner disabled "soon" |
| chapter-2-introduction-to-operating-systems.html | ✅ PASS | ✅ | 5/5 | ✅ 4 specifics | prev → cover · next → 4 |
| chapter-4-the-abstraction-the-process.html | ✅ PASS | ✅ | 5/5 | not sampled | 2 · 5 |
| chapter-5-interlude-process-api.html | ✅ PASS | ✅ | 8/8 | not sampled | 4 · 6 |
| chapter-6-mechanism-limited-direct-execution.html | ✅ PASS | ✅ | 6/6 | not sampled | 5 · 7 |
| chapter-7-scheduling-introduction.html | ✅ PASS | ✅ | 6/6 | not sampled | 6 · 8 |
| chapter-8-scheduling-the-multi-level-feedback-queue.html | ✅ PASS | ✅ | 5/5 | not sampled | 7 · 13 |
| chapter-13-the-abstraction-address-spaces.html | ✅ PASS | ✅ | 5/5 | not sampled | 8 · 15 |
| chapter-15-mechanism-address-translation.html | ✅ PASS | ✅ | 6/6 | not sampled | 13 · 16 |
| chapter-16-segmentation.html | ✅ PASS | ✅ | 6/6 | ✅ 3 specifics | 15 · 18 |
| chapter-18-paging-introduction.html | ✅ PASS | ✅ | 5/5 | not sampled | 16 · 19 |
| chapter-19-paging-faster-translations-tlbs.html | ✅ PASS | ✅ | 3/3 | ✅ 4 specifics | 18 · 21 |
| chapter-21-beyond-physical-memory-mechanisms.html | ✅ PASS | ✅ | 6/6 | not sampled | 19 · 22 |
| chapter-22-beyond-physical-memory-policies.html | ✅ PASS | ✅ | 6/6 | not sampled | 21 · 26 |
| chapter-26-concurrency-an-introduction.html | ✅ PASS | ✅ | 6/6 | not sampled | 22 · 28 |
| chapter-28-locks.html | ✅ PASS | ✅ | 9/9 | ✅ 2 specifics | 26 · 30 |
| chapter-30-condition-variables.html | ✅ PASS | ✅ | 8/8 | not sampled | 28 · 31 |
| chapter-31-semaphores.html | ✅ PASS | ✅ | 11/11 | ✅ 3 specifics | 30 · 32 |
| chapter-32-common-concurrency-problems.html | ✅ PASS | ✅ | 8/8 | not sampled | 31 · 36 |
| chapter-36-io-devices.html | ✅ PASS | ✅ | 8/8 | ✅ 2 specifics | 32 · 39 |
| chapter-39-interlude-files-and-directories.html | ✅ PASS | ✅ | 9/9 | ✅ 1 specific | 36 · 40 |
| chapter-40-file-system-implementation.html | ✅ PASS | ✅ | 8/8 | not sampled | 39 · 42 |
| chapter-42-crash-consistency-fsck-and-journaling.html | ✅ PASS | ✅ | 7/7 | ✅ ref-5 real but bot-blocked (see below) | 40 · next disabled (last) |

**Site-level**
- Link sweep: ✅ 0 dead internal `.html` links across 23 pages, including `"*.html"` strings inside `<script>`. Anchors: ✅ 0 dangling `#id`.
- Cites: ✅ 0 broken cites, 0 orphan refs on every page. ~75 distinct external URLs fetched with a browser UA: all 200 except chapter 42 ref-5.
- Cover ↔ disk: ✅ 22 cards = 22 files.
- Bilingual: ✅ all four layers on every page; 0 `en-only` without `lang="en"`; storage keys `ostep-lang` / `ostep-reading-mode` / `ostep-theme` throughout. The standard-copy vs easy-only count gap (~10 per chapter) is structural (myth/truth boxes pair standard + en by design).
- Shelf: ✅ `book-qa index.html --kind shelf`; diff scoped to the `BOOK:operating-systems-three-easy-pieces` fence + Systems count 5 → 6.
- Curator-region: not run (no baseline — genesis wave, directory untracked).
- Faithfulness caveat: spot-check of 20+ specifics across 9 of 22 chapters (2, 13, 16, 19, 28, 31, 36, 39, 42) against `src/ostep.txt` and live sources — not an exhaustive audit. All sampled specifics faithful and correctly cited.

**Finding (non-blocking) — fixed:** chapter 42 ref-5 (`olstrans.sourceforge.net`, Tweedie OLS 2000 ext3
talk) sits behind Cloudflare and intermittently answers 403 with a JS challenge; content confirmed real. The
chapter-42 author added the CHECKLIST Part IV `<em>` note outside the `<a>` (host + "intermittently 403");
`book-qa` re-run: ALL CHECKS PASS.

**Verdict: ✅ PASS** — every page passes book-qa; zero dead links/anchors/cites; no unsourced or invented
specific in the sample.

---

## Reproduce the gate

```
cd systems/operating-systems-three-easy-pieces
book-qa index.html --kind cover
for f in chapter-*.html; do book-qa "$f" chapter-13-the-abstraction-address-spaces.html --kind chapter; done
```

Use an OSTEP chapter as the template: the TLPI scaffold carries `tlpi-*` keys and false-fails, and a page
compared with itself false-fails the title check (so check chapter 13 against any other OSTEP chapter).
