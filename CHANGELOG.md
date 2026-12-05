# ASL Scenario Card Maker — change log

Each release is kept as its own file in `versions/` (for example `ASL_Scenario_Card_Maker_v1.0.html`).
The version number shows next to the title in the app's toolbar, and cards saved with **Save card** record the version that saved them.

Numbering: from v1.5 on, each change gets the next third number (1.5.1, 1.5.2 …) until the next major upgrade, which moves to a new second number (1.6). The first number goes up for a big change such as a new template.

## 1.5.7 — 2026-12-04
- Board layout: shaded areas shade whole hexes, so their edges follow the hexsides (the vertical hexsides on a turned board, the zigzag of hexsides elsewhere). Every hex whose centre is inside the dashed box is shaded; the box snaps between rows of hex centres and the shading follows it live while you drag. "Shade whole hexes" (on by default) switches back to plain rectangles.

## 1.5.6 — 2026-11-17
- Saved files (card .json, PNG, PDF) are named in upper case by default, e.g. `A102-RACE-TO-THE-RIVER.pdf`, `…-FRONT.png`, `…-BACK.png`.
- Zoom for the card page: − / + buttons (50%–300%), the percentage button returns to actual size, and Fit sizes the card to the window (the old behaviour). Ctrl/⌘ + mouse wheel or a trackpad pinch over the card also zooms. The zoom level is remembered in this browser; zooming never changes the exported card.

## 1.5.5 — 2026-11-05
- Counter palette: every nationality has a **Captured** button. It lists another nationality's support weapons (choose which with "from"; German defaults to Russian, Allied nationalities to German) and places them with a blue border to mark them as captured.

## 1.5.4 — 2026-11-05
- Counter palette: new **Watercraft** list (under "Both sides") with VASL's assault and motor boats, rafts, landing craft (LCP(L), LCA, LCVP, LCM(3), LCI(S), LCT(4), Daihatsu, Shohatsu) and the landing-craft markers (DP, Aground, Broached, LC crew).
- Amphibious vehicles (LVTs, DUKWs) stay in their nationality's vehicle lists, as in VASL.

## 1.5.3 — 2026-11-04
- Counter palette: the horse counter is listed with each of its faces, Horse (1), Horse (2) and Horse (3), so a single horse for a mounted SMC can be placed. VASL keeps all three on one piece.

## 1.5.2 — 2026-11-04
- Counter palette: new **Fortifications** list (under "Both sides" in the list picker) with VASL's foxholes, trenches, A-T ditches, wire, barricades, roadblocks, PFZs, sangars, PTO/BRT pieces, mines, fortified buildings, strongpoints, caves, cupolas, pillboxes and tunnels.
- Counters that share a name but have different pictures (e.g. 1S/2S/3S foxholes) are no longer merged.
- A saved VASL catalogue is rebuilt automatically the next time the palette opens.
## 1.5.7-freeform (branch `freeform-ob`, experimental)
- OB rows in ASL OB panels are placed freely: drag a row by its grip (⠿, left of the row on hover) anywhere inside the panel's padded area.
- Rows snap to an 8 px grid; hold Alt while dragging (or with the arrow keys) to place without snapping. Arrow keys nudge a focused grip.
- Drag a row's right edge to set its width (text wraps); double-click the edge to return to automatic width.
- "OB grid" in the toolbar shows the grid; it never prints or exports, and it also appears while dragging.
- Cards made with the flowing layout keep their look: row positions are measured from it the first time they open.
- The panel grows to fit its lowest row. Indent, ↑/↓ and "Beside row above" are not needed here and are hidden.
- SASL OB sections still use the flowing layout.

## v1.5.1 — 2026-10-29
Everything since v1.5 (these went out as unnumbered updates):

**Board layout**
- Overlays draw between the boards and the red shading; shading is always on top, with board numbers and overlay IDs above it.
- Board list grouped into ASL boards (any number), Deluxe boards (lettered boards with large hexes, a–l, and "dx" boards), Fortenberry boards (##a / ##b), ASL Starter Kit boards (standard-size lettered boards, gSK, iSK) and Historical ASL maps; everything else is Third-party. Overlays grouped into ASL and Deluxe, ASL overlays by terrain. Groups can be collapsed (remembered in the browser), with Collapse all / Expand all.
- Zoom in / out / Fit (buttons, + / − / 0 keys, ⌘/Ctrl + scroll wheel); the work area scrolls when zoomed.

**ASL card**
- The board configuration grows in proportion until it meets the room beside the Balance text (which wraps to make room), the top of the Turn Record Chart box, and either the intro text (when the map clears the "Board Configuration" heading's words) or the heading.
- Turn Record Chart reinforcement symbols: the first mover's in the upper-left corner, the side setting up first in the upper-right.
- Special Rules text is justified.

**OB rows (ASL panels and SASL OB sections)**
- Optional plain-text line under a row's "Elements of …" heading (+ Text line).
- Rows can be moved up and down; separate ← Indent and Indent → buttons.
- "Beside row above" puts a row in the space to the right; rows side by side become columns sized by their counters, with headings wrapping inside, and the rows set beside sit at the right.
- The hidden + box no longer takes up layout room.

**Both templates**
- Titles shrink to fit their line.
- Counter palette includes dismantled (dm) machine guns and other dismantlable support weapons; an older saved palette is rebuilt automatically.

**Repository**
- Moved to GitHub; KF1 sample artwork removed; README and GPL-3.0 license; the build runs from any folder.

## v1.5 — 2026-10-28
- **Overlays in the board layout.** Loading the boards folder now also reads its `overlays` folder (and bundles such as Standard_overlays.zip). In the Board layout panel, switch the list from **Boards** to **Overlays** (with search).
  - Click an overlay to put it on the selected board (or drag it onto any board). It snaps exactly onto the board's hexes, and moves to another board if you drag it there.
  - **Turn 60°** (R; Shift+R turns back) steps the overlay through orientations a–f about the hex it sits on; **Reverse** turns it 180°. Orientations VASL doesn't supply a picture for are drawn by turning picture "a".
  - Overlays turn and move with their board, are removed with it, and are drawn on the card under any red shading.
  - **Overlay IDs** are shown on each overlay in the editor (a small tag on the edge of its reference hex) and, with **Board & overlay IDs on the card** ticked, on the card too.
  - The "In use" line names each overlay with its board hex and orientation, VASL style, e.g. "X11 on 24P5 (a)"; **Put list in board note** includes them.

## v1.4 — 2026-10-28
- Board layout: shaded (out-of-play) areas are now **red** instead of grey, in the editor and on the card.
- Board layout: each board's number now sits in the **corner where the board's own ID is printed** (lower-left on an unturned geomorphic board), and moves with the board when it is rotated or reversed (a reversed board's number goes to its upper-right).

## v1.3 — 2026-10-28
- **Board layout from your VASL boards.** Click **Board layout** in the toolbar (or hover the board box on the card and click **Board layout…**). The first time, click **Load boards folder…** and choose your VASL `boards` folder; each board's picture is read in your browser and kept in its storage (nothing is uploaded). Load the folder again whenever you get new or updated boards.
  - Board list with pictures and a search box (240 board files: geomorphic, Action Pack, HASL maps, bundles such as Festung Budapest).
  - Click a board to add it beside the others, or drag it into place. Boards snap edge to edge.
  - **Rotate 90°** (R) and **Reverse** (end for end); **Remove** (Delete).
  - **+ Shaded area** darkens part of the layout to show it is out of play; drag it and drag its corner to size it. It snaps to half hexes and only darkens the boards.
  - **Board numbers** printed on the boards (on/off). The bar along the bottom lists the boards in use, e.g. "Boards in use: 24, 3 (reversed), 44"; **Put list in board note** copies it into the ASL card's board note.
  - **Place on card** draws the layout into the ASL board configuration box or the SASL Initial Mapboard Configuration. The layout is saved with the card, so the button reopens it for changes. Undo works on it.
- Board names drop leading zeros ("01" shows as "1").

## v1.2 — 2026-10-28
- **Counter palette from VASL.** Load your VASL module (.vmod) once with **Counter palette → Load VASL module…**; it is read in your browser and kept in the browser's storage (nothing is uploaded, and the counter art is not built into this file).
  - Counters are listed by nationality (the 20 VASL O/B tabs) and VASL's own groups (SQ, HS, SMC, SW, Gun, Veh, Air, Other), with a search box.
  - Counter fronts only, drawn the way VASL layers them (e.g. squad face + class badge; guns unlimbered; broken sides, backs and play markers left out).
  - Hover any OB counter row (ASL panels and SASL OB sections) and click **Counters…**: the palette opens on that side's nationality. Click a counter to fill the row's next empty box, or drag it onto any row. ⅝″ counters go into large boxes automatically.
  - Counters placed on a card are copied into the card, so loading a newer VASL later never changes existing cards. To update the palette for a new VASL release, load the new .vmod the same way.
- The card moves left while the palette is open so the two don't overlap.

## v1.1 — 2026-10-27
- Every card page (ASL front and back page, SASL mission) now carries a small grey notice centred along the bottom edge: "This template is for personal use only." It appears in PDF and PNG exports.

## v1.0 — 2026-10-25
First version-controlled release. Everything built so far:

**ASL scenario card (8.5 × 11)**
- Editable title, scenario ID, designer, history, Victory Conditions, Balance, Special Rules and Aftermath; logo, photo and board images.
- Nationality symbols (built-in, plus your own images, which can be deleted); multi-symbol images widen up to a fixed limit while the OB stays put.
- Turn Record Chart with reinforcement marks, shading and half-turn end; defaults "DEFENDER Sets up First" / "ATTACKER Moves First".
- OB panels with counter rows, quantities, ½″ / ⅝″ counters, drag to reorder, side art; optional back page.
- Mini-map sizing rules (largest square to the TRC, right-justified, tall maps centred, sideways boards 0.5″ tall, N arrow tucks in beside the map).
- Special Rules can continue in the right column from a chosen rule; Aftermath can start in the right column.
- OB boxes keep at least 4 px of padding on every side.

**SASL mission card**
- Template picker (ASL / SASL); each template keeps its own saved card.
- Header with logo, badge, Mission number, Ⓟ mark, title and rule; optional photo.
- Two-column sections that can be added, removed, reordered and started in the right column; Mission Tables with added columns (new sub-heading defaults to "Level"), rows, and centred text.
- Order of battle sections below SEQUENCE with nationality symbols and counter rows.
- Initial Mapboard Configuration with the N arrow pointing up or right (the diagram moves over to fit).
- Outline bullets (• – ◦ ▪) in any text, with Tab / Shift+Tab.
- Tables in text: paste from Word / Excel / another card, or build one (Grid… with rows, columns, heading row, shading, centring, side box, and an Activation table layout); Shade, Center, Top, Lines, Merge, Unmerge, Head row, +R / −R / +C / −C. A table belongs to the rule above it and never gets its own number.

**Both templates**
- Undo / Redo (⌘Z, ⇧⌘Z / Ctrl+Y), kept across reloads.
- Fit check names the section that is cut off.
- Save / Open card (.json), Export PNG and PDF.
- Header stays fixed at the top of the window; instruction text spans the full width.
