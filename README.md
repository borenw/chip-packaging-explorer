# 📦 Advanced Packaging Explorer

**▶ Open the tool:** [`index.html`](index.html) · **Live:** https://borenw.github.io/chip-packaging-explorer/

An interactive, single-file explainer for **how a package re-connects two chiplets**. Pick an example and see a labeled cross-section plus a plain-language breakdown of the die-to-die path, pitch, cost, and a real-world part.

## Examples

| Example | Die-to-die medium | Pitch | Real-world |
|---|---|---|---|
| **MCM on organic substrate** | package-substrate copper traces | coarse (C4 ≈130 µm) | AMD server MCMs, RF/PA modules |
| **2.5D silicon interposer** | Si-interposer RDL + µbumps + TSVs | fine (µbump ≈40–55 µm, RDL sub-µm) | GPU + HBM on TSMC CoWoS, Xilinx SSIT |
| **EMIB (embedded bridge)** | small Si bridge embedded in the substrate | fine, but only locally | Intel Sapphire Rapids, Stratix FPGAs |
| **LGA package** | *board attach, not die-to-die* — flat lands into a socket | land ≈1 mm | Intel LGA1700, AMD SP5 |

The first three are ways to **connect two dies inside the package** (the "substrate connects 2 dies" question); **LGA** is included because it's the other common "substrate" question — how the whole package meets the board (the socketed alternative to soldered BGA balls).

## Tech notes

- **No build, no dependencies.** Single `index.html`; the cross-sections are inline SVG drawn from a tiny JS helper, so they stay crisp and are easy to edit.
- Colors are consistent across all four diagrams (legend on the page): dark-blue = silicon die, gray = Si interposer/bridge, tan = organic substrate, green = PCB; copper/gold circles distinguish C4 bumps vs fine µbumps vs BGA balls; gold rectangles = LGA lands.

## License

MIT — see [LICENSE](LICENSE).
