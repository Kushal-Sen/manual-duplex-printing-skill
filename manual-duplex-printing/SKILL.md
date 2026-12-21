---
name: manual-duplex-printing
description: Print a PDF double-sided on a printer with no automatic duplex, in two passes with a single reload, so the finished stack comes out in page order with no hand sorting. Includes a 2-sheet calibration that works for any printer.
---

# Manual double-sided printing, in order, on any printer

Goal: pass 1 prints one side of every sheet, the user turns the stack over ONCE and reloads it, pass 2 prints the other side, and the finished stack is already in page order with page 1 face up on top. Nobody sorts sheets by hand.

Two printer behaviours decide the settings, and both differ between printers:
- **Feed:** after the reload, is the sheet printed first in pass 1 fed first in pass 2, or last?
- **Output:** does the finished pile have the last-printed or the first-printed sheet on top?

So never guess the settings for an unknown printer. Calibrate once (section 3), then save a profile (section 2).

## 1. The reload ritual (always the same)

Say this to the user word for word, every time:
> Wait until pass 1 has finished. Pick up the output pile exactly as it lies. Turn it over as one block, like turning a book page, so the unprinted side faces up. Keep the top edge of the pages going into the printer first. Fan the sheets, take any other paper out of the tray, and load the stack without changing the order.

Different ways of turning the stack over give different feed orders, so the ritual must not change between calibration and real jobs.

## 2. Printer profiles

Keep one row per printer the user owns. Settings are the macOS print dialog's **Paper Handling > Sheets to Print / Sheet Order** (other systems have equivalent "odd/even pages" and "reverse order" options).

| Printer | Pass 1 | Pass 2 | Final step | Status |
|---|---|---|---|---|
| Example: HP DeskJet 4800 series | Even Only, **Reverse** | Odd Only, **Reverse** | None | Verified with a 10-page test |

## 3. Calibration for a new printer (2 sheets, 4 pages)

1. Make a 4-page PDF with large labels: "PAGE 1 – TOP", "PAGE 2 – TOP", "PAGE 3 – TOP", "PAGE 4 – TOP" (the word TOP at the top of each page). Use light colours to save ink. Used paper is fine: print the labels in a new colour on old sheets.
2. Pass 1: **Even Only, Normal** (prints 2, then 4).
3. User does the reload ritual.
4. Pass 2: **Odd Only, Normal** (prints 1, then 3).
5. Ask the user what is on **both sides** of each sheet and what is face up on top of the pile. Read the backs, not just the fronts: order can look right while the backs are wrong.
6. Look up the result:

| Pairs you got | Face up on top | Use for real jobs |
|---|---|---|
| 1/2 and 3/4 | PAGE 1 | Pass 1 Even **Normal**, pass 2 Odd **Normal** |
| 1/2 and 3/4 | PAGE 3 | Pass 1 Even **Reverse**, pass 2 Odd **Reverse** |
| 1/4 and 3/2 | PAGE 3 | Pass 1 Even **Normal**, pass 2 Odd **Reverse** |
| 1/4 and 3/2 | PAGE 1 | Pass 1 Even **Reverse**, pass 2 Odd **Normal** |

If an EVEN page is face up on top (the pile comes out the other way round), use the row for the matching pairs and add a final step: "turn the finished stack over once".
If the second side is upside down relative to the first, the reload is going in the wrong edge first; fix the ritual wording for this printer (e.g. "bottom edge in first") and repeat the test.

7. Confirm with a small real test (10 pages, 5 sheets) using the chosen settings, then add the printer's row to section 2.

## 4. Prepare the PDF

- All pages the same paper size and portrait. Scale odd-sized scans onto the paper size; rotate landscape pages onto portrait pages so every sheet feeds the same way.
- Total page count must be EVEN (add a page at the end if needed).
- If a section (letter, each enclosure or annexure) must start on a fresh sheet, pad any section with an odd page count with one page.
- Never leave a padding page truly empty: put a small centred line "This page is intentionally left blank". Some drivers skip empty pages, which pushes every later back one sheet out of step.
- Show the user a preview laid out sheet by sheet ("Sheet N: front p.X | back p.Y") and a short plan table before printing.

## 5. Printing on a Mac with Preview (when driving the computer)

1. Put the PDF in a folder the Mac can reach and open it in Preview: cmd+O, cmd+shift+G, type the full path, Return, Return.
2. cmd+P. Check the printer name and the status line under it ("Media Empty", "Ink low"); mention them before a long job. If the dialog has a "Two-Sided" option, the printer can duplex automatically; use that instead.
3. Expand **Paper Handling** and set Sheets to Print and Sheet Order for pass 1 from the profile. Zoom in to confirm, then Print. The dialog does not remember these settings and its position can move between openings: screenshot first, click from that.
4. For a page range: triple-click From, type, Tab, cmd+A, type, Tab, then zoom to check. Start ranges on an odd page so the dialog's odd/even matches the document's.
5. Give the user the reload ritual. Wait for "loaded".
6. Set pass 2 from the profile, confirm, Print.
7. Tell the user what the top sheet should show, and ask them to check the first two sheets back to back. If a sheet jams or two feed together, ask for the last good pair and reprint from there with a narrower range.
