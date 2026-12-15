# Mental Gymnasium — Issue 2 · InDesign package

`Mental-Gymnasium-Issue-2.idml` rebuilds the Issue 2 page visualizer (the HTML flat plan) as an
editable InDesign document. It has live text frames, paragraph styles, swatches and master pages
with automatic page numbers, and the photos are placed in it.

## Open it

1. **Install the fonts in `Fonts/` first**: Crimson Pro, Open Sans and Courier Prime. All three
   are free under the SIL Open Font License; the licence files are next to the fonts. If they are
   missing, InDesign substitutes other fonts and every line break moves.
2. In InDesign: **File › Open › `Mental-Gymnasium-Issue-2.idml`**, then **File › Save As** an
   `.indd`. From then on the `.indd` is the master copy. Make later edits there, not in the HTML.

## How the document is set up

| | |
|---|---|
| Size | A5 (148 × 210 mm), facing pages, 20 pages. Bleed is 3 mm; the cover and back-cover colour fields run into it. |
| Masters | **A-Typed Pages** (cream paper + centred folio) on pp. 2–11 · **B-Tennis Text** (cream + right folio) on pp. 12, 14, 16, 18, 19 · **C-Tennis Photo** (right folio only) on pp. 13, 15, 17 · covers (pp. 1, 20) use no master |
| Page numbers | Automatic page-number markers on the masters |
| Layers | **Layout** holds everything that prints. **Notes** is a non-printing layer with the planning notes: each note sits on the pasteboard beside its page, and the decisions log sits to the left of the cover. Hide the Notes layer to get a clean view. |
| Placeholders | The "cover artwork: open" label and the p. 11 dashed outline and label are set to non-printing (Attributes panel). They show on screen but never print. |

**Paragraph styles:** Body Typed, Typed Heading, Typed Section Label, Typed Running Head, Contents Head, Contents Entry, Folio, Folio Tennis, Cover Mono,
Cover Mono Large, Cover Title, Back Mono, Back Quote, Tennis Running Head, Tennis Running Head
Centered, Tennis Title Lead, Tennis Title, Tennis Section Label, Tennis Heading, Tennis Body,
Tennis Close Lead, Tennis Close, Tennis Byline, Placeholder Label, and Note Head / Body / Open /
Edit / Decided for the planning notes. Change a style once and every page that uses it updates.

**Swatches (RGB process colours, named in the Swatches panel):** Cover Navy #003153 · Cover Art #0C4066 ·
Cover Ink #F1EFE8 · Cover Mono #C6CBD3 · Back Green #1C4332 · Back Ink #F2EEE3 · Back Mono #D1D8CD ·
Cream Paper #F6F3E8 · Typed Ink #072533 · Folio Grey #747474 · Tennis Ink #172421 · Tennis Label
#5D6A63 · Contents Head #404854 · Contents Entry #7D7C75, plus three note colours.

## Typed pages (pp. 3–10)

The typed stories use the tennis story layout: two columns on the same margins, gutter and type
size as the tennis pages. **Body Typed** now has the tennis body metrics (Crimson Pro 2.65 cqw on
3.35 cqw leading, ragged right, no hyphenation) in the Typed Ink colour.

- **Headings:** each story opens with a heading placed like the tennis headings: *Fractured
  Fluidity* (p. 3), *A Developmental Playground* (p. 5) and, on p. 9, *Fractured Fluidity* with a
  small "Continued" label above it. The titles come from the printed contents. Styles: **Typed
  Heading** and **Typed Section Label**. Pages that continue a story start higher, where the
  heading would otherwise be.
- **Balanced columns:** each page has one "Start in Next Column" break at the midpoint of its text,
  so the two columns end together. The break sits on a paragraph that was cut in two (the body
  style has no indent or space-before, so the cut is invisible). When you edit the text on one of
  these pages, move or remove that setting (Paragraph panel › Keep Options › Start Paragraph).
- **Running heads:** every typed page carries one at the top left, in the tennis running-head
  position and look (small caps, tracked). It is the title of the story the page belongs to:
  *Fractured Fluidity* (pp. 3–4 and 9–10) or *A Developmental Playground* (pp. 5–8). Style:
  **Typed Running Head**. On a story's first page it repeats the heading below it; delete it there
  if you don't want that.

## Photos

- P3, P7 and P9 are **embedded** on pp. 13, 15 and 17, so the file opens without missing links.
  Copies are in `Links/`.
- **P5 is not placed yet.** It is the spare photo and a candidate for the open image slot on p. 11.
- **Resolution:** these are web copies, 648 × 1152 px. At their size on the page that works out to
  about **158 ppi**. Print needs about 300 ppi, so swap in originals **at least 1230 px wide**:
  select the frame, then **File › Place** with "Replace Selected Item" ticked. You can also use
  Links panel › Unembed, then Relink.

## Before print

- **Colours are RGB.** Convert the swatches to CMYK, or let the export do it, according to your
  printer's profile. Navy and dark green change most on uncoated stock, so get a proof.
- **Line breaks:** InDesign sets the text with its own composer, so a few line endings may differ
  from the browser version. Keep the Paragraph Composer or switch to the Single-line Composer
  in the styles, to taste.
- **Two-column tennis pages:** the right column begins with a "Start in Next Column" paragraph
  setting (Paragraph panel › Keep Options). If an edit makes the left column overflow, move that
  setting.
- Run **Preflight** (Window › Output › Preflight) for overset text and missing fonts. Then use
  **File › Package** once the final photos are in.

## How it was checked

- **Structure:** an automated checker found every part, ID, style, colour and layer reference
  valid and resolved (0 problems).
- **Independent import:** the file was opened in Scribus 1.6, an independent IDML importer. It
  imported all 20 pages, the fonts, colours and photos, and the page-by-page comparison against
  the HTML matched.
- **Adobe InDesign 22 (cloud render):** the file opens as exactly 20 pages in the right order,
  with the photos, the two-column text (typed and tennis pages), the story headings, the master page numbers (left and right pages) and the
  bleed fields all in place. The non-printing notes and placeholders stay out of the output.
  Adobe's render server does not have Crimson Pro, Open Sans or Courier Prime, so it set the text
  in a substitute font. That check covers structure and positions, not the real typography.
  On your machine, with the fonts installed, compare the line breaks and the first-line
  positions against the HTML.
