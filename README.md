# Manual duplex printing skill for Claude

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for printing double-sided on printers that **can't print on both sides automatically**, so the finished stack comes out **in page order with no hand sorting**.

You print one side, turn the stack over once, print the other side, and you're done. Page 1 is on top, every sheet is paired correctly, and both sides face the same way.

## Why this exists

Manual duplex usually goes wrong in one of three ways: the backs land on the wrong sheets, the finished stack comes out backwards, or every page after a skipped blank page is one sheet out. The fix depends on two things that differ between printers:

- **Feed:** after you reload the stack, does the printer take the first-printed sheet first, or the last?
- **Output:** does the finished pile have the first-printed or the last-printed sheet on top?

Instead of guessing, the skill runs a **2-sheet calibration** once per printer and picks the right *Odd/Even* and *Normal/Reverse* settings from a small table.

## What the skill does

- Prepares the PDF: even page count, sections starting on a fresh sheet, landscape pages rotated so every sheet feeds the same way, and "This page is intentionally left blank" on padding pages so the driver doesn't skip them.
- Shows a sheet-by-sheet preview (front | back) before printing.
- Gives one fixed, word-for-word reload instruction so the result is repeatable.
- Runs the two passes with the right settings for your printer (it includes step-by-step notes for macOS Preview's print dialog).
- Asks you to check the back of the first two sheets, because the order can look right while the backs are wrong.

## Install

- **Claude apps:** download [`manual-duplex-printing.skill`](manual-duplex-printing.skill) and add it as a skill in your Claude settings (if your plan or organisation allows custom skills).
- **Claude Code / Agent SDK:** copy the [`manual-duplex-printing/`](manual-duplex-printing) folder into your skills directory (for example `~/.claude/skills/`).

## First use: calibrate your printer

The skill checks whether it already knows your printer. The first time you use it on a printer, it offers this 4-page test before the real job; after the test passes, it saves the settings and skips the test from then on.


1. Print [`assets/calibration-test-A4.pdf`](assets/calibration-test-A4.pdf) (or the [Letter](assets/calibration-test-Letter.pdf) version): **Even pages only, Normal order**.
2. Pick up the pile exactly as it lies, turn it over as one block like a book page, keep the top edge going in first, and load it without reordering.
3. Print **Odd pages only, Normal order**.
4. Note which pages ended up back to back, and which page is face up on top. Look up your settings:

| Pairs you got | Face up on top | Pass 1 | Pass 2 |
|---|---|---|---|
| 1/2 and 3/4 | PAGE 1 | Even, Normal | Odd, Normal |
| 1/2 and 3/4 | PAGE 3 | Even, Reverse | Odd, Reverse |
| 1/4 and 3/2 | PAGE 3 | Even, Normal | Odd, Reverse |
| 1/4 and 3/2 | PAGE 1 | Even, Reverse | Odd, Normal |

If an even page is on top instead, use the row for your pairs and turn the finished stack over once at the end. Or just ask Claude to run the calibration with you, and it will work this out.

## Verified printers

| Printer | Pass 1 | Pass 2 |
|---|---|---|
| HP DeskJet 4800 series | Even, Reverse | Odd, Reverse |

Tried it on another printer? Open an issue or a pull request with your result.

## Licence

MIT. See [LICENSE](LICENSE).
