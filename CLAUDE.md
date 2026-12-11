# Rules for Claude sessions working on this repository

This repository holds the study content for **Wolff**, a personal FRCS (Tr & Orth) revision app on the owner's Galaxy Watch. The watch downloads `content/` from here. The owner is an orthopaedic surgeon with no coding experience: explain things plainly and do the technical work yourself.

**This repository is PUBLIC.** Everything pushed here is published.

## Hard rules
1. **Never copy text, tables, figures or images** from books, websites, papers or guidelines. Write every question, card and explanation **in your own words**. Facts are fine; wording and pictures are not.
2. **Never put the revision books (PDFs), or any part of them, in this repository.** They live only in the owner's private repository `Muntasir1995/wolff-books`, which you read but never copy into here.
3. Every new item has `"status": "draft"`. The watch shows it as **DRAFT - verify**. Only the owner marks items `"verified"`.
4. **Never change or reuse an existing `id`.** The owner's progress is saved against it. Edit an item's text in place if needed; to remove one, ask first.
5. **Always change `contentVersion`** in `content/manifest.json` when content changes (e.g. `"2026-12-14-phone-spine"`). Otherwise the watch won't see the update.
6. Write commits with a GitHub no-reply address only. Never add an email address or other personal details anywhere.
7. Check everything (below) before pushing. If the watch finds a problem it rejects the whole update.

## Writing questions from the revision books
If asked for questions "from the books" or from a named book, read it from `Muntasir1995/wolff-books` (ask the owner to give this session access if you can't). The books:

| File in wolff-books | Source `name` to use | `version` |
|---|---|---|
| `trompeter-elliott-trauma.pdf` | `Trauma for the FRCS (Tr + Orth) Examination – Trompeter & Elliott (OUP)` | `1st ed., 2016` |
| `phadnis-revision-notes.pdf` | `Revision Notes for the FRCS (Tr & Orth) – J Phadnis` | `2014` |
| `hanoun-concise-notes.pdf` | `Concise Orthopaedic Notes: Revision Aid for FRCS – Hanoun et al.` | `PDF edition (cites 2020 data)` |

For a book source, `url` is `""` (the watch then shows "Book · check your copy"). Use today's date for `lastChecked`. Where a fact also comes from a guideline (NICE, BOAST…), add that as a second source with its `https://` link.

Book-based items go in `content/book-sbas.json` (ids `bk-sba-<region>-<topic>`) and `content/book-cards.json` (ids `bk-fc-<topic>`). Other new items go in `content/sbas.json` / `content/flashcards.json`.

## The format
Full rules: `content/schema/*.schema.json`. Copy the shape of an existing item. Every item has:
- `id`: unique, lowercase-with-hyphens
- `region`: `hip`, `knee`, `foot_ankle`, `spine`, `shoulder_elbow`, `hand_wrist`, `paediatrics`, `trauma` or `basic_science`
- `topics`: a list of topic words. Reuse existing topic words where they fit, so items link up.
- `status`: `"draft"`
- `sources`: at least one `{ "name", "version", "url", "lastChecked" }`. `url` must start with `https://` or be `""`; `lastChecked` is `"YYYY-MM-DD"`.
- optional `paperIds`: ids that exist in `papers.json` or `guide-papers.json`

**SBA:**
- `stem`: a clinical scenario, as in the exam.
- `options`: exactly 5, with ids `"A"`–`"E"` in that order, each `{ "id", "text" }`. Options should be plausible.
- `answer`: one of `"A"`–`"E"`. Vary the correct letter across a batch.
- `explanation`: why the answer is right and why the others are wrong, kept short.
- `keyPoint`: one line, **at most 140 characters**.

**Flashcard:**
- `deck`: `"core"` or `"classifications"`.
- `front`: short.
- `back`: short; use `\n` for new lines. Remember it's read on a watch.

## Before pushing, check
- Every file parses as JSON and matches its schema.
- No `id` is duplicated across all files, and no existing id has changed.
- Each SBA has exactly 5 options A–E, the `answer` is one of them, and the `keyPoint` is ≤ 140 characters.
- Every `paperIds` entry exists; dates are valid; links start with `https://` or are empty.
- Any new file is listed in `manifest.json` (`moreSbas`, `moreFlashcards`, `morePapers`).
- `contentVersion` has changed.

Write a quick throwaway script to run these checks, but don't commit it. Then commit straight to `main` and push. Tell the owner what you added and how to see it: **on the watch, Settings → Content updates → Update now** (otherwise it updates by itself once a day on Wi-Fi).

## Medical accuracy
Write at FRCS (Tr & Orth) level, using current UK practice (NICE, BOAST, BOA). If the book is older than current guidance, follow the current guidance and say so in the explanation. If you're unsure of a fact, leave the item out rather than guess.
