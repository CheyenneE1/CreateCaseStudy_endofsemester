Verifier: independent re-verification agent (fresh context; did not author the documents or make the corrections).

# Re-verification Report, Round 4: correction commit f906c49 (2026-12-15)

## Frozen-tree word counts (whitespace-split, PowerShell `-split '\s+'`, empty tokens dropped)

| Document | Start | End | Changed during run? | Required range | In range? |
|---|---|---|---|---|---|
| case-study/Walmart_Additional_Sources.md | 4,811 | 4,811 | No | 3,000-5,000 | Yes (189 words of headroom; up 110 from round 3) |
| case-study/Walmart_Case.md | 2,898 | 2,898 | No | 1,500-3,000 | Yes (102 words of headroom) |
| case-study/Walmart_Supplement.md | 1,470 | 1,470 | No | 500-1,500 | Yes (30 words of headroom; down 13) |

The three case documents did not change during the run, and they match commit f906c49. **The report is valid for that tree.** I edited no file other than this report.

**Working tree note.** `git status` shows one uncommitted change, `VERIFICATION_PLEDGE.md` (last write 22:05:42). It is not a case document and not part of f906c49, so the report is not voided. See O-3.

**What I examined.**
- The full diff `git diff f906c49~1 f906c49`: 12 files. In scope were 6 content files, about 45 changed lines: ai-usage-log.md, the Additional Sources (8 changed lines), the Supplement (1 deleted row), the R3 source notes file (1 line) and submission/ITEC617_Case_Study_Report_DRAFT.md (about 14 lines). I also examined the 6 export files. I did not review the round-3 report itself, which this commit added.
- 16 items: D-1 to D-15 and observation O-4.
- Every changed line, checked against the files in sources/, verification-debt.yaml, Source_Registry.md, the three earlier reports, the submission draft and ai-usage-log.md.
- Quotation check on changed lines. There are 3 double-quoted spans:
  - "(general)" is a label, not a quotation.
  - "multiplied." matches N8 ("Problems have multiplied").
  - The new R3 sentence ("During the forecast period, robotic bin picking ... 64% CAGR over the same period.") has no other copy in sources/. Checking it against the original was NOT RUN (see below).

---

## Part 1: Status of earlier findings

Totals: **12 FIXED, 2 PARTLY FIXED, 1 NOT FIXED** of D-1 to D-15. O-4 is also FIXED.

| ID | Status | Evidence |
|---|---|---|
| D-1 | FIXED (in the case package) | Additional Sources line 328 now reads: "Claude drafted all three documents. The student author is responsible for reviewing and accepting them." The same claim is still live in the submission draft (see E-1). |
| D-2 | PARTLY FIXED | Line 331 no longer says everything was corrected ("most were then corrected") and it names the third check. The new clause, "findings left as the author's call are listed below", is only partly true. B1 and B3 appear in the Bias bullet, but F4 does not appear anywhere below it (see E-2). |
| D-3 | FIXED | Line 332 adds: "Two gaps remain: the critical view rests on one secondhand source ..., and no warehouse worker or associate speaks in the case." |
| D-4 | FIXED | Line 333 now reads: "Items still open in `verification-debt.yaml` at completion (see also Section 6, Gaps)". The five items match the five open entries in the yaml (unverified/flagged; the market-size entry has status removed). |
| D-5 | FIXED | Line 339 now reads: "checked against the saved source files only, not against the original publications." |
| D-6 | FIXED | Line 5 now reads "listed in Section 2 of this document" (Section 2 is the Annotated Bibliography). It also discloses the arithmetic and "(general)" definitions. |
| D-7 | FIXED | Line 326 now lists 8-K, 10-K, earnings call, two Talk Business articles, critical coverage, two industry reports and a competitor announcement: 9 items. These map to F1, F2, P4, P1, P3, N8, R1, R3 and R2, which matches the "Found by: Claude" lines. The wording "industry reports" is a minor issue (see E-4). |
| D-8 | FIXED | The glossary row for Greenfield / brownfield is deleted. The term is still defined in Section 3 (line 76), with the "(general; see R1)" marker, so the verification-debt entry for "(general)" definitions is still accurate. |
| D-9 | FIXED (in repo terms) | R3 notes line 34 now supports the figures with a verbatim quotation from the article. The quotation is not in the file's Excerpts section, so it cannot be cross-checked inside the repo. Checking it against mmh.com was NOT RUN (HTTP 403). No case document uses these figures. |
| D-10 | FIXED | Line 106: "Independent publication; the analyst firm (Interact Analysis) is interested, since forecasts are its product." This matches the R1 notes file and parallels the R3 annotation. |
| D-11 | FIXED | Draft line 104 says "PDFs were exported to `exports/`". The three PDFs now exist (Part 3). |
| D-12 | FIXED | Draft line 84 now separates the catches. Claude's self-check caught the split quote and "Dallas", and the independent checks caught the role overstatement. This matches ai-usage-log line 85. A minor wording issue remains (see E-6). |
| D-13 | PARTLY FIXED | The draft table was updated to 4,700 / 2,900 / 1,470. The Additional Sources is now 4,811 words, because this same commit added 110, so "about 4,700" is stale again. The suggested note about how close the Supplement is to its cap was not added (see E-5). |
| D-14 | NOT FIXED (as of f906c49) | Draft line 74 is unchanged: "Open items are listed in `verification-debt.yaml` and in the verification pledge." In the committed tree, the pledge's open-items table is still empty and the pledge is unsigned. An uncommitted working-tree edit fills in a draft table (O-3), but it is not part of the commit under review. |
| D-15 | FIXED | Line 15 now reads "about three weeks after a Supermarket News summary (October 9) of a Wall Street Journal report". N8 is dated October 9, and October 9 to October 29 is 20 days. Line 34 now reads "two trade-press summaries of Interact Analysis market reports". |
| O-4 | FIXED | ai-usage-log.md now has one copy of the block, in Session 2 (lines 88-97), which is the right place in time. It reports the round-3 results rather than anticipating them. A blank-line issue remains (see E-8). |

---

## Part 2: New defects in commit f906c49

Count: **1 major, 6 minor, 1 cosmetic**. The case documents carry 2 minor (E-2 and E-3, both in Additional Sources Section 7) and 1 more minor (E-4) in the same section. The rest are in the submission draft and the usage log. No new defect was found in the Main Case or the Supplement.

**E-1. MAJOR (unsupported claim, now inconsistent with the D-1 fix). submission/ITEC617_Case_Study_Report_DRAFT.md line 102: "Claude drafted the Additional Sources, Main Case and Technical Supplement ... and I reviewed them."**
This is the claim D-1 removed from the Additional Sources, and it now contradicts line 328 there ("The student author is responsible for reviewing and accepting them"). Nothing in the repository records the review: the "Where AI helped / where I intervened" section for Session 2 is still a placeholder. The line was not changed in this commit. It is reported here because the D-1 fix created the inconsistency.
*Fix:* the author confirms the review and records it in the log. Otherwise, change the line to "...; I am responsible for reviewing them."

**E-2. MINOR (unsupported cross-reference). Additional Sources line 331: "findings left as the author's call are listed below."**
- B1 and B3 appear in the Bias bullet that follows.
- F4 does not appear in item 5, the Limitations or Section 6. F4 is the market size, which is derived from a T2 trade-press summary of an Interact Analysis report that was not read.

*Fix:* add to the Limitations: "The market size in the Supplement is derived from a trade-press summary of an Interact Analysis report; the report itself was not read." Or change the clause to "two (balance) are noted in the next bullet."

**E-3. MINOR (imprecise count). Line 331: "found more, mostly overstatements in this note".**
The round-3 report had 15 findings. Six were in this note (D-1 to D-5 and D-7), and a seventh (D-6) was in the header. The other 8 were in the Supplement, the source notes and the submission draft. "Mostly" overstates the share.
*Fix:* "found more, including several overstatements in this note".

**E-4. MINOR (inconsistent description). Line 326 calls R1 and R3 "two industry reports".**
They are MMH trade-press articles about Interact Analysis reports that were not read. The submission draft, after the D-15 fix, calls them "two trade-press summaries of Interact Analysis market reports".
*Fix:* "two trade-press articles on industry forecasts".

**E-5. MINOR (stale number, the D-13 residual). Draft line 30: Additional Sources "about 4,700".**
The actual count is 4,811.
*Fix:* "about 4,800". Optionally note that the Supplement is 30 words under its cap.

**E-6. MINOR (ambiguous wording). Draft line 84: "The independent checks caught errors the author had missed".**
The draft is written in the student's voice, so "the author" reads as the student. The errors in question were in Claude's drafts and were missed by Claude's self-check.
*Fix:* "caught errors Claude's own check had missed".

**E-7. MINOR (overstated completion, the same pattern as D-2). ai-usage-log.md line 97: "Claude fixed these as well."**
On this report's evidence, 12 of 15 were fixed: D-2 and D-13 are only partly fixed, and D-14 is not fixed in the commit.
*Fix:* "Claude fixed most of these; a fourth independent check (verification-report-2026-12-15-round4.md) reviewed the result."

**E-8. COSMETIC (markdown). ai-usage-log.md: this commit deleted the blank line between line 26 (the last Session 1 action bullet) and the heading "### Where AI helped / where I intervened" at line 27.**
The new Session 2 block (line 97) is also followed directly by the same heading at line 98, with no blank line between them. In CommonMark the headings still render as headings, but this breaks the usual style rule that a heading has a blank line before it (markdownlint rule MD022).
*Fix:* restore a blank line before both headings.

---

## Part 3: Exports

- **Markdown copies.** `exports/*.md` match `case-study/*.md` after HTML comments are removed. In fact they are byte-identical: matching SHA-256 hashes (Additional Sources FD0C4B5C..., Case 599C57B8..., Supplement A1762C49...). The current case documents contain 0 HTML comments, so stripping removed nothing. The export copies also have no comments. They reflect the documents as committed in f906c49, after this commit's edits.
- **PDFs.** All three exist:

  | File | Size |
  |---|---|
  | Walmart_Additional_Sources.pdf | 325,149 bytes |
  | Walmart_Case.pdf | 150,580 bytes |
  | Walmart_Supplement.pdf | 128,939 bytes |

  Each starts with a `%PDF-1.4` header and ends with `%%EOF`. They are well-formed in structure and not trivially small.
- **PDF content and rendering: NOT RUN.** I cannot render PDFs or extract their text in this environment. I cannot confirm that the PDFs contain the current text, render the tables and blockquotes correctly, or match the .md files.

---

## Observations

- **O-1.** The new R3 quotation (D-9 fix) sits in "Usefulness for the case" instead of the "Excerpts" section, where the file's other verbatim text is kept. It would be easier to audit in Excerpts.
- **O-2.** Several ai-usage-log figures in the new block are consistent with the earlier reports:
  - 99 spans, 94 exact and 2 misquotes;
  - 0 critical, 5 major and about 29 minor;
  - round 2: 27 fixed, 3 partly fixed and 3 not fixed (two of them author's calls, B1 and B3; C4 needed no action);
  - 11 new defects in round 2;
  - round 3: 12 of 13 fixed, 15 new defects, 3 of them major.

  "3 left as author's calls" is a fair reading of round 2's B1, B3 and C4.
- **O-3.** The uncommitted `VERIFICATION_PLEDGE.md` edit is marked as a draft for the author. It fills the open-items table with 8 rows, which are consistent with verification-debt.yaml and Section 6. It also refers to "rounds 2 to 4" and "four independent agent passes", which depends on this report. The checkboxes and signature are still empty. If it is committed as is, D-14's cross-reference becomes partly supported. The pledge still needs the author's signature.
- **O-4.** The unchanged Main Case italic note (line 5) says the case is "based entirely on public sources". The Additional Sources header now discloses general-knowledge definitions in the Supplement. This is not a defect in the Case itself, which contains no "(general)" items, and it is outside this diff.

---

## Checks not run

- **The R3 quotation against the original article:** NOT RUN. mmh.com returned HTTP 403 to a web fetch. No other quotation in the changed lines needed checking against an original.
- **PDF rendering and content:** NOT RUN. No PDF renderer or text extractor was used. Only existence, size and header/trailer were checked.
- **Markdown lint:** NOT RUN as a tool. Markdown was checked by reading the changed regions: tables keep their column counts, and the nested list in Section 7 keeps its indentation.
- **Whether the author actually reviewed the drafts:** NOT RUN. This cannot be determined from the repository (E-1).
- **Full re-read of unchanged text:** NOT RUN. This pass covered the diff, the 16 items above and the cross-document consistency of the changed claims.

---

## Suggested priority

1. E-1: the author confirms or rewords "I reviewed them". Also D-14: commit the pledge draft, or drop the reference.
2. E-2, E-3 and E-4 in Section 7. These are short edits, and Additional Sources has 189 words of headroom.
3. E-5, E-6 and E-7 in the draft and the log, then E-8.

If any of these are fixed, re-verify that round with an agent that did not make the fixes.
