# hardwareScara

*Deutsche Fassung: [README.de.md](README.de.md)*

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24749339.svg)](https://doi.org/10.5281/zenodo.24749339)

![The assembled Scara arm (green print): round base, upper arm, forearm with the toothed belt](doc/images/scara_arm.jpg)

A small SCARA arm from the 3D printer with two joints and two stepper motors.
It is a trainer for the classroom: polar coordinates, two-dimensional motion,
G-code and a first Python program. The arm draws with a fineliner, pushes a
ball at a goal wall, and its repeatability can be measured with a dial gauge.
The whole mechanism is six printed parts, two bearings sizes, one belt and two
motors.

| Drawing | Goal wall | Repeatability |
|---|---|---|
| ![White Scara drawing with a fineliner held at the end of the forearm](doc/images/stift_zeichnen.jpg) | ![Top view: the arm pushes a ball towards a goal wall](doc/images/torwand_a.jpg) | ![Dial gauge touching the hand of the forearm](doc/images/messuhr.jpg) |

Teaching material (student guide, teacher notes with solutions, in German) is
part of the software project **appRobotScara** (see [Software](#software)).

## How it works

- **Links.** Upper arm and forearm are each 147.5 mm long (axis to axis);
  reach 295 mm.
- **Drive.** Two NEMA 14 pancake stepper motors sit in the base. Each carries
  a 10-tooth pinion (module 0.5) that drives a printed 140-tooth gear:
  ratio 14.
- **Axis X: upper arm.** The gear is part of the printed gear shaft, which
  turns the upper arm.
- **Axis Z: forearm.** The second gear shaft carries a printed HTD 5M pulley
  with 31 teeth. A closed belt HTD 5M, 450 mm (90 teeth), 10 mm wide, runs
  along the upper arm to a second 31-tooth pulley that is printed into the
  forearm.
- **Angles against the base line.** Because the Z motor is in the base and
  drives through the belt, the forearm keeps its orientation in space when
  only X moves. Both motor angles are therefore measured against the same
  base line, not against each other, which keeps the forward kinematics
  short: x = 147.5 (cos X + cos Z), y = 147.5 (sin X + sin Z).
- **Bearings.** The upper arm turns in the base on one 6810 bearing
  (50 × 65 × 7 mm). Four 6704 bearings (20 × 27 × 4 mm): two at the elbow,
  one in the upper arm where the gear shaft comes out, one between gear shaft
  and base.

![CAD rendering of the assembly](doc/images/scara_render.png)

There are no end stops: students turn the arm into its home position by
hand, then reset the position to zero. The controller drives exactly what it
is told (370° is 370°), and the arm can hit its own housing behind the base.
Fix the base to the table with double-sided tape (a clamp works too);
otherwise the arm walks and measurements are worthless.

## Parts list

Short version of [`bom/bom.csv`](bom/bom.csv); the CSV is authoritative and
holds the notes, sources and prices (most prices still open).

| Id | Part | Qty | Note |
|---|---|---|---|
| S01 | Base | 1 | printed, `mechanics/ScaraRobot_01_Base` |
| S02 | Gear shaft (140 T, module 0.5) | 1 | printed, `mechanics/ScaraRobot_02_GearShaft` |
| S03 | Timing pulley HTD 5M, 31 T | 1 | printed, `mechanics/ScaraRobot_03_Pulley`, sits on the gear shaft |
| S04 | Upper arm | 1 | printed, `mechanics/ScaraRobot_04_FirstArm`, 147.5 mm |
| S05 | Forearm | 1 | printed, `mechanics/ScaraRobot_05_SecondArm`, 147.5 mm, 31 T pulley printed in |
| S06 | Forearm screw | 1 | printed, `mechanics/ScaraRobot_06_SecondArmScrew` |
| S07 | Base cover | 1 | printed, `mechanics/ScaraRobot_07_BaseCover`, clicks into the base |
| S08 | Pen holder | 1 | printed, `mechanics/ScaraRobot_08_PenHolder`, example; students may design their own |
| P01 | Stepper motor NEMA 14 pancake with 10 T pinion | 2 | e.g. 36 mm round pancake 6BYG1204-A-6QHT (rated up to 2.6 A), run at 1.2 A |
| P02 | Timing belt HTD 5M, closed, 450-5M (90 T), 10 mm wide | 1 | confirmed on the arm |
| P03 | Ball bearing 6704-2RS, 20 × 27 × 4 | 4 | 2 elbow, 1 upper arm, 1 gear shaft/base |
| P05 | Ball bearing 6810-2RS, 50 × 65 × 7 | 1 | upper arm in the base |
| P06 | Flat head countersunk screw M3 × 6, hex socket (ISO 10642) | 4 | motors to the base, 2 per motor |
| P07 | Controller board hardware3Driver | 1 | separate project, see below |
| P08 | Motor cable | 2 | 12 cm, Molex PicoBlade 1.25 mm to 4-pin 1.5 mm, ready-made, see hardware3Driver doc/02 |
| P09 | USB-C PD trigger board, fixed 12 V | 1 | 20 V variant works too |
| P10 | USB-C power supply with Power Delivery (laptop charger) | 1 | 12 V × 3 A is enough |
| P11 | Two-core wire, red/black, short | 1 | trigger board to controller board, soldered |
| P12 | Set screw M3, hex socket (ISO 4026) | 1 | secures the pulley on the gear shaft; length not critical, e.g. M3 × 12; any longer M3 screw works |

Printed parts are PLA, typically 0.15 mm layer height and 15 % infill.

## Electronics and firmware

The controller is the board **hardware3Driver** (ESP32 + 3 × TMC2209, runs
the unmodified [FluidNC](https://github.com/bdring/FluidNC)). It is the same
board as in the larger arm MakerArm 7M; the Scara uses one board with the
axes **X** (upper arm) and **Z** (forearm), Y is free. Ordering the board,
flashing FluidNC and the motor cables are documented there:
<https://github.com/ChKendel/hardware3Driver>, release v1.0.0 archived as
DOI [10.5281/zenodo.24739404](https://doi.org/10.5281/zenodo.24739404).

The FluidNC configuration of the Scara is
[`firmware/scara_xz.yaml`](firmware/scara_xz.yaml). FluidNC treats the
joints as linear axes, so "mm" means degrees: 200 steps × ratio 14 × 32
microsteps / 360 = 248.888 steps per degree. Feed rate F is therefore in
degrees per minute. Upload the file as `config.yaml` through the FluidNC web
UI and set Wi-Fi with `$Sta/SSID=...` and `$Sta/Password=...`.

The board carries a LIS2DH12 accelerometer. It does not see rotations about
vertical axes, which is all the Scara does, so it is not used here.

## Power supply

A USB-C PD trigger board set to 12 V (the 20 V variant works as well) on an
ordinary USB-C laptop charger. The trigger board's output is soldered to the
controller board with a short two-core wire. With 5 V the motors run, but
weakly, and stall at medium feed rates.

## Assembly

![Exploded view of the assembly with red numbers 1 to 5](doc/images/zusammenbau_schritte.png)

*Exploded view of the assembly; the red numbers 1–5 give the order of assembly (also as `doc/images/zusammenbau_schritte.svg`).*

**Belt position matters.** Mount the belt so that Z = 0 puts the forearm in
line with the upper arm. The teaching material assumes this home position
"stretched out = 0/0"; after switching on, stretch the arm and reset the
position to zero.

Step-by-step guide (preparing the base, assembly in class):
[`doc/assembly.md`](doc/assembly.md).

## Software

- **appRobotScara**: web page with jog buttons and a G-code field, and the
  Python class `Robot` (`python/robot.py`) with `gotoMotorXZ`, `gotoCoordXY`
  and `position`, for use from a student's laptop. Student guide and teacher
  notes are in that project.
- `legacy/`: older software, among it the earlier Python scripts that talked
  to FluidNC directly over WebSocket; kept for reference, no longer
  maintained ([`legacy/README.md`](legacy/README.md)).

## Repository layout

| Folder | Content |
|---|---|
| `mechanics/` | Fusion 360 (`.f3d` per part, `.f3z` assembly), STL and 3MF of the printed parts, STEP for some of them |
| `firmware/` | FluidNC configuration `scara_xz.yaml` |
| `bom/` | parts list `bom.csv` |
| `doc/images/` | photos and drawings |
| `legacy/` | older software, see above |
| `LICENSES/` | licence texts |
| `CHANGELOG.md`, `CITATION.cff` | versions; citation metadata (GitHub "Cite this repository", Zenodo) |

## Licences

Copyright Christoph Kendel. All photos by the author. Details in
[`LICENSE`](LICENSE), full texts in `LICENSES/`.

| What | Licence |
|---|---|
| Mechanical design (`mechanics/`) | CERN-OHL-W-2.0 |
| FluidNC configuration and scripts (`firmware/`, `legacy/`) | GPL-3.0-or-later |
| Documentation, drawings, photos (`README*`, `doc/`, `InfoMaterial/`) | CC BY 4.0 |

Source location: <https://github.com/ChKendel/hardwareScara>. Under
CERN-OHL-W section 4.1 this address must stay visible on hardware made from
these sources.

## Citing

Kendel, C. (2026). *hardwareScara: 3D-printed two-motor SCARA arm for the
classroom* (v1.0.0) [Physical object]. Zenodo. <https://doi.org/10.5281/zenodo.24749340>

The DOI <https://doi.org/10.5281/zenodo.24749339> always resolves to the latest
version. Machine-readable: [`CITATION.cff`](CITATION.cff) (GitHub "Cite this
repository"). OSHWA certification is applied for.
