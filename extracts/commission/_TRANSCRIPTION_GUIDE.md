# Transcription guide for Commission base-text extracts

Internal standard for every file in `extracts/commission/`: a faithful, diffable transcription of the Commission proposal
**COM(2026) 11 final** (CELEX 52026PC0011), so that
`git diff --no-index ../commission/COM-2026-11_<slice>.md ../council/ST-<nnnn>-<yyyy>_<slice>.md`
shows what a compromise text changes.

## Source of truth
- Proposal: `../../sources/commission/COM-2026-11_proposal_2026-01-20.pdf` (memorandum, recitals, Arts 1–122, financial statement).
- Annexes I–III: `../../sources/commission/COM-2026-11-ANNEX_annexes_2026-01-20.pdf`.

Work from the file on disk, never from memory or a web summary.

## How these files were made
A script read the text, the paragraph positions and the footnotes from the PDFs and wrote the Markdown. No text was retyped.
Checks: every article 1–122 and recital 1–172 is present once and in order. The words of the recitals and articles were compared with
the HTML version on EUR-Lex; no difference in wording remained.
**Not transcribed:** the legislative financial and digital statement at the end of the proposal PDF.

## Faithfulness rules
- Keep the proposal's own article, paragraph and point numbering, also where it skips or repeats a number.
- Keep square brackets and placeholders exactly as printed.
- Errors in the source stay as printed. They are listed in
  [`../../docs/commission-proposal.md`](../../docs/commission-proposal.md#drafting-quirks-in-the-source).

## Structure and anchors
- One file per slice in [`../../tracker.yaml`](../../tracker.yaml) `extract_slices`, named `COM-2026-11_<slice>.md`.
- Anchors: `article-N`, `recital-N`, `annex-N`. Council versions reuse them.
- Footnotes: `[fn N]` in the text, the footnote text at the end of the slice.
- Each file opens with a blockquote: source, date, file number, "working transcription, not an official text", link to `NOTICE`.

## Links
Relative links only. Run `python3 .claude/skills/transcribe-council-extract/linkcheck.py .` from the repo root before committing.
