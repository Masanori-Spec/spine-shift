# SpineShift

**What actually needs to move when a new book set arrives?** Plan a small shelf reshuffle without splitting series, disturbing the requested order, running out of height, or spending the space reserved for future volumes. Local-only, dependency-free at runtime; Japanese and English interfaces.

[日本語](README.md) · [Model & rationale](docs/model.md) · [Comparisons](docs/comparison.md) · [Verification](docs/verification.md)

## Try it in 30 seconds

Unzip or clone this project and open **`index.html`** in a modern browser. No account, server or build step. Choose **English** at the top.

1. The default collection gains the fictional Cobalt set. Only Echo needs to move: 140 mm of existing spines from B to C.
2. Load **Enough total space, no fit**. Two 300 mm shelves and three indivisible 175 mm sets (growth included) leave 75 mm spare in aggregate, but none of the shelves can hold two sets.
3. Change shelf A to 349 mm: just 1 mm more is needed. Change it to 350 mm: the arrangement fits. Expanding the clear working space of B alone by the same amount would also work.

![Actual English browser result showing alternative 50 mm repairs](docs/evidence/repair-en.png)

## Use your own measurements

- Enter shelves in reading order. Enter the clear span and usable height, allowing for fixed obstructions and any safety margin. Treat spans separated by a fixed divider as separate shelves
- Enter sets in the exact desired sequence. Each must stay on one shelf. Measure total occupied spine width, the tallest item and the growth gap you want beside the set. Mark a set as **New** if it has no current shelf
- The suggested plan first minimizes changes of shelf among existing sets. Among tied plans it minimizes the total physical width moved. New sets are counted separately. Per-shelf notes distinguish occupied width, committed growth and unallocated spare width
- On an infeasible input, check the maximum placeable prefix and every shelf that can make the entire plan work on its own by gaining clear width. Each suggested amount is the exact minimum for that particular shelf; the same constraints and sequence remain in force
- Download plain-text plan notes or save/restore the measurements as JSON. There is no autosave. Loading a sample or a valid file replaces the current inputs. Invalid files leave them intact

## Why build it?

Other tools estimate aggregate storage or coordinate full collection moves. Whole-segment constraints, existing order and growth space already exist. This project emphasizes two narrower questions for one small bookcase: **minimize the number of existing sets that change shelves**, and **identify the exact single-shelf clearance threshold that rescues an impossible arrangement**. [Primary-source comparison](docs/comparison.md)

## Verification and limits

Run `node --test test/core.test.js`. The solver was compared against an independent exhaustive assignment oracle on 2,000 small instances, including exact/one-millimetre-short rechecks of 1,147 repair options. See [the browser checks](docs/verification.md) for the local-file entry point, JSON round trips, actual download contents, keyboard use and a 360 px viewport.

Supports 1–24 shelves and 1–120 sets, whole millimetres only. Does not check structural loads, depth, handling order, individual book weights or movement within a shelf. All provided examples are fictional.
