# Case for Transistor Tester

A 3D-printable enclosure for the M12864 transistor tester, with a battery compartment and a
friction-fit knob for the rotary encoder.

## Credit and licence

The design is by **Egil Kvaleberg** (egil), May 2016:
[Case for M12864 transistor tester](https://www.thingiverse.com/thing:1580922), licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Everything in this folder is under the same
licence; see [`LICENSE`](LICENSE). The repository's MIT licence does not cover it.

## Changes from the original

`transistor_tester.scad` is the original with these changes:

- The default `part` is `"top"` instead of `"demo"`.
- A duplicate `batt = [54.0, 26.0, 17.0];` line, which repeated the same value already set near the top,
  is removed.
- The source is reformatted with [topiary](https://github.com/tweag/topiary) (`just fmt`). That changes
  only line breaks, indentation and the position of some trailing comments.

`tests/` is new: it renders the top, bottom and knob, checks that each part is a single clean solid, and
checks that the two halves close without overlapping (`just test`).

## Printing and assembly

From the original's notes:

- Assemble the top and bottom with four M3×15 (or so) countersunk screws. Thread the four holes in the
  top with an M3 tap first.
- Print the top upside-down. Neither half needs supports; add a brim if it warps.
- The knob is a friction fit. A 5.6 mm inner diameter worked for the original; adjust
  `knob_inner_dia` if yours is loose or tight.
- Route the battery wire as shown on the Thingiverse page so it doesn't get pinched.
- The case fits the M12864 variant only. Compare your PCB with the photos on the Thingiverse page
  before printing.
