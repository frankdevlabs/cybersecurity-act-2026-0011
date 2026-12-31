# Cybersecurity Act Revision Tracker — File 2026/0011 (COD)

A personal, open tracker for the **revision of the Cybersecurity Act** ("The Cybersecurity Act 2"). Strand: cybersecurity — the mandate
of ENISA, European certification of products, services and entities, the security of ICT supply chains and high-risk suppliers.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is set once in [`tracker.yaml`](tracker.yaml).

> **Scope.** This repo tracks **one file only: `2026/0011 (COD)`** — Commission proposal
> **COM(2026) 11 final** of 2026-01-20, which replaces Regulation (EU) 2019/881.
> It is **not** the NIS2 amendment (`2026/0012 (COD)`) of the same day, **not** NIS2 itself (`2022/2555`) and **not** the Cyber
> Resilience Act (`2024/2847`), which have their own trackers. See [`tracker.yaml`](tracker.yaml) (`file_id` vs
> `keep_apart`) and [related instruments](docs/instruments/related-instruments.md) for why they are kept apart.

**Current status:** Council and Parliament have no position yet. The Council Presidency issued a compromise text on the whole act on
2 December 2026: it drops the designation of countries and looks at suppliers one by one. In Parliament the ITRE committee has a draft
report and 841 more amendments, but no vote yet. Full snapshot in **[`STATUS.md`](STATUS.md)**.

---

## How this repo is organised

The repo deliberately separates three layers so that links stay stable over time:

| Layer | Folder | What it is | Mutable? |
|---|---|---|---|
| **Primary sources** | [`sources/`](sources/) | Register of every official document, with links to authoritative copies | append-only |
| **Operative-text extracts** | [`extracts/`](extracts/) | Diffable plain-text of the operative articles, for `git diff` across versions — [`commission/`](extracts/commission/) is the Commission base text, [`council/`](extracts/council/) the compromise text, [`parliament/`](extracts/parliament/) the committee texts | versioned |
| **Analysis** | [`docs/`](docs/) | The human-readable analysis that links *to* the layers above | living |

### Navigation

- **`STATUS.md`** — where the file stands right now (one screen).
- **[`TIMELINE.md`](TIMELINE.md)** — full chronology, every entry linked to a source.
- **[`docs/summary.md`](docs/summary.md)** — the plain-language summary.
- **[`docs/what-changed.md`](docs/what-changed.md)** — current law, the proposal and the compromise text, per provision.
- **[`docs/commission-proposal.md`](docs/commission-proposal.md)** — digest of the Commission proposal's explanatory memorandum.
- **[`docs/advisory/`](docs/advisory/)** — state of the advisory-body opinions.
- **[`docs/institutional-positions.md`](docs/institutional-positions.md)** — Commission vs Council vs Parliament comparison table.
- **[`docs/member-state-positions.md`](docs/member-state-positions.md)** — what individual Council delegations are saying.
- **[`docs/fault-lines.md`](docs/fault-lines.md)** — the contested issues.
- **[`docs/stakeholders.md`](docs/stakeholders.md)** — NGO / industry / academic positions.
- **[`docs/provisions/`](docs/provisions/)** — one file per tracked provision.
- **[`docs/instruments/`](docs/instruments/)** — what changes per amended/repealed instrument (driven by `tracker.yaml` `instruments`).
- **[`sources/README.md`](sources/README.md)** — the document register.
- **Dutch memo** (private; needs access) — [Memo Cybersecurity Act: stand van zaken 31 december 2026](https://claude.ai/artifact/PCLWDnu4XUnTej6qiEdvoX).
- **[`extracts/commission/`](extracts/commission/)** — base-text extracts of the Commission proposal (the diff baseline).
- **[`extracts/council/`](extracts/council/)** — operative-text extracts of the Council compromise text (ST 16558/26).
- **[`extracts/parliament/`](extracts/parliament/)** — amendments of the ITRE draft report, the four ITRE amendment files, the IMCO opinion
  and the BUDG budgetary assessment.

---

## Linking conventions

1. **Relative links only.** Never link to `github.com/...` absolute URLs inside the repo — relative
   paths survive renames, forks and a move to a private mirror.
2. **Deep-link into extracts, not PDFs.** GitHub's PDF viewer does not support reliable
   `#page=` anchors, so to point at a specific article use the markdown extract's heading anchor,
   e.g. `extracts/commission/COM-2026-11_title4a-supply-chain-framework.md#article-103`.
3. **Source PDFs are committed in `sources/`**, with two exceptions. The compromise text ST 16558/26 is a LIMITE text that leaked: the
   repo has the extracts and a link to the copy at Agence Europe, not the PDF. WK 15415/26 is only linked because of its size. The
   register also records the document number and the Council register reference. See [`NOTICE`](NOTICE) §2. The markdown extracts
   in [`extracts/`](extracts/) remain the *linkable* working copies — link `extracts/...md#anchor`, not `sources/...pdf#page`.

## Naming convention for documents

`<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — the stable document number first,
ISO date last, so chronological sort always works
(e.g. `ST-9399-2026_progress-report_2026-05-22`).

## Contributing / adding a document

Open an issue using [`.github/ISSUE_TEMPLATE/new-document.md`](.github/ISSUE_TEMPLATE/new-document.md),
or run the `register-document` skill: it adds the entry to [`data/documents.yaml`](data/documents.yaml),
regenerates the register row in [`sources/README.md`](sources/README.md), and (if it is a new compromise
text) hands transcription to the `transcribe-council-extract` skill for a matching set under
[`extracts/`](extracts/).

---

## Reusing this template for another EU file

This repo was built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).
To track a different file: *Use this template* → fill `tracker.yaml` → run `python3 bootstrap.py` →
follow the template's `SETUP.md`.

## Disclaimer & licence

This is a **personal project** published in a personal capacity. It is **not legal advice** and does
**not** represent the views of any employer. See **[`DISCLAIMER.md`](DISCLAIMER.md)**.

- Original analysis and commentary in this repo: licensed under **CC BY 4.0** — see [`LICENSE`](LICENSE).
- EU documents and third-party works are **not** covered by that licence — see [`NOTICE`](NOTICE).
