# Changelog

All notable changes to this project are listed here, newest first. Hardware
and documentation share one version number; the Git tag of a version is
`v<version>`.

## v1.1.0 – 2026-12-19

Archived on Zenodo: DOI [10.5281/zenodo.25414115](https://doi.org/10.5281/zenodo.25414115)
(all versions: [10.5281/zenodo.24749339](https://doi.org/10.5281/zenodo.24749339)).

- Base (S01): source location `github.com/ChKendel/hardwareScara` debossed
  in the round outer wall (Arial bold, 0.6 mm deep), as CERN-OHL-W
  section 4.1 asks. Fusion source, STEP, STL and 3MF replaced by the
  current design of the base, printed and in use: wider flange with lugs
  (footprint 124 × 125 mm instead of 100 × 126 mm), so the arm tips over
  less easily.
- STEP added for the pulley (03), the upper arm (04) and the forearm
  screw (06): every printed part now has a STEP file.

Known limitations of this version:

- Prices in the parts list are not filled in.

## v1.0.0 – 2026-12-02

First release, archived on Zenodo: DOI [10.5281/zenodo.24749340](https://doi.org/10.5281/zenodo.24749340)
(all versions: [10.5281/zenodo.24749339](https://doi.org/10.5281/zenodo.24749339)).
The arm as built and used in class since 2025 (white and
green kits), reorganised as an open-hardware project in November 2026.

- Mechanics (`mechanics/`): Fusion 360 sources (`.f3z` assembly, `.f3d`
  for parts 01–06), STL and 3MF of the eight printed parts (base, gear
  shaft, pulley, upper arm, forearm, forearm screw, base cover, pen
  holder), STEP for base, gear shaft, forearm, base cover and pen holder.
- Drive: two NEMA 14 pancake steppers with 10-tooth pinions on printed
  140-tooth gears (ratio 14); forearm via a closed HTD 5M belt (450 mm,
  10 mm wide) between two printed 31-tooth pulleys; bearings 6810 (base)
  and 4 × 6704.
- Controller: one hardware3Driver board (axes X and Z), unmodified FluidNC
  v4.0.0; configuration `firmware/scara_xz.yaml`.
- Parts list `bom/bom.csv`, assembly guide `doc/assembly.md` (German:
  `doc/assembly.de.md`), READMEs in English and German.
- Licences: mechanical design CERN-OHL-W-2.0, documentation CC BY 4.0,
  configuration and scripts GPL-3.0-or-later (`LICENSE`).
- `legacy/`: older sender scripts, superseded by appRobotScara; the old
  Node simulator was removed from the tree (still in the Git history).

Known limitations of this version:

- STEP files are missing for the pulley, the upper arm and the forearm
  screw (Fusion sources and STL/3MF are included).
- No source location or version marked on the printed parts yet (CERN-OHL-W
  section 4.1 asks for the source location on products made from these
  sources); planned as an embossed text in the base.
- Prices in the parts list are not filled in.
