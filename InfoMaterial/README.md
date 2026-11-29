# InfoMaterial

Teaching material (German) from the computer science script of the
Kantonsschule Wattwil, chapter 3.7 «Robotik → Roboter-Arm».

| File | What it is |
|---|---|
| `Robotik_Intro.pdf` | printed chapter, version 2025 |
| `Robotik_Scara.tex` | LaTeX source of the chapter, version 2026 (newer than the PDF) |
| `05_Robotik_Scara/Bilder/` | all images the `.tex` includes, under the paths it expects |
| `Images/` | images used earlier in this repository |

`Robotik_Scara.tex` is a chapter, not a stand-alone document: it starts with
`%!TeX root=../Informatik.tex` and uses macros of the script (for example
`\task`). To build it, include it in a document that defines these macros.
Web addresses in the text (`fluidncred…`, `sim…`, `fluidnc.local`) are those
of the 2025/2026 school setup and are outdated.

Licence: CC-BY-4.0 (see `../LICENSE`).
