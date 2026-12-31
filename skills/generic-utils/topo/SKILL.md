---
name: topo
description: Draw an architecture or infrastructure diagram as one self-contained HTML page, with vendor-coloured tiles, a port on every arrow, usage bars, monthly cost per resource, and stage buttons for a change over time. Use for an architecture, component, infrastructure or network diagram, or a migration shown in stages.
---

# Topo

One HTML file, nothing loaded from outside, readable in any browser. Start from `assets/template.html`. Do not write the page from scratch.

## What the reader must get from the first version

People ask for these one by one when they are missing, so put them in from the start:

- Every component as a tile with its real name and one quiet line of facts (size, version, address).
- Domain names on the paths people and machines come in by.
- The port, or what moves, on every arrow. What is open to whom on every machine that listens.
- Usage bars (CPU, memory, storage) on the machines that have them, from real readings.
- Estimated monthly cost under each resource that bills, and a total.
- For a change over time, one picture with stage buttons, not several pictures.

## Steps

1. **Read the real system first.** Take components, ports, addresses, sizes and usage from the cloud account, the infrastructure code or the running hosts. Never draw from memory of what a stack usually looks like. Keep a note of where each number came from.
2. **Copy `assets/template.html`** to the project (a `docs/diagrams/` folder is a good home) and set the title, the search description and the picture's `aria-label` (one sentence stating what the picture shows).
3. **Draw the scene** inside the `<svg>` (viewBox 1200 by 700):
   - A tile is a 56 px rounded square (`rx="13"`) in the vendor's colour with a white glyph from `<defs>`, its name 76 px below the tile's top and a `sub` line 16 px under that.
   - Glyphs are on a 24 by 24 grid with a 1.8 stroke. Add one to `<defs>` when none fits. They are your own simple marks in the vendor's colour, never copied vendor artwork.
   - Boundaries (a region, a network, a host) are rounded rectangles, dashed when they are a network line and solid when they are a machine. Name each in its top left corner with class `zone`.
   - Keep everything on a grid: shared baselines, even gaps, arrows that run straight or turn once.
4. **Arrows.** `wire` is what stays, `hot` is what the change adds, `hot flow` is a flow in motion. Every arrow carries a short label: a port, a protocol, or what moves.
5. **Stages.** Mark what belongs to one stage with `s1`, `s2`, `s3` (`s12` for the first two) and name the three buttons. Drop the buttons and the classes for a picture with one state.
6. **Numbers.** Fill the `bars` and `facts` objects in the script, one entry per stage. Write in the comment above them where each number was measured and when. Mark a guess with the note `est.` and tell the user which numbers are guesses. Prices are list prices unless read from a bill, and say so.
7. **Look at it** in a browser at full width and at a narrow width, in every stage. Labels must not collide or leave their box. The picture scrolls sideways under 860 px instead of shrinking its text.
8. **Show it.** Open the file for the user, or publish it as a page when the session can, and keep the file in the project.

## Rules of the look

- Dark graphite ground, one accent colour for what changes, vendor colours only on tiles.
- Words stay short: a name, a fact, a port. No paragraph on the page, no legend. If a mark needs explaining, change the mark.
- A cost is one amount under the thing that bills it. Never print $0: a resource that costs nothing gets no cost line, and a stage whose total is zero leaves the total card out (an empty string in `facts` hides its card). A bar is a label, a percent and a thin bar; amber from 85 percent.
- Fixed numbers from the day it was drawn, not live readings. Say so when you hand it over.

## Vendor colours that have worked

| Kind | Colour |
|---|---|
| AWS compute | `#ED7100` |
| AWS database | `#C925D1` |
| AWS storage | `#7AA116` |
| PostgreSQL | `#336791` |
| Cloudflare | `#F38020` |
| Our own services | `#0f766e` |
| People, laptops, neutral parts | `#3f3f46` |
