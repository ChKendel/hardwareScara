# hardwareScara

*English version: [README.md](README.md)*

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24749339.svg)](https://doi.org/10.5281/zenodo.24749339)

![Der zusammengebaute Scara (grüner Druck): runder Sockel, Oberarm, Unterarm mit dem Zahnriemen](doc/images/scara_arm.jpg)

Ein kleiner SCARA-Arm aus dem 3D-Drucker mit zwei Gelenken und zwei
Schrittmotoren. Er ist ein Trainer für den Unterricht: Polarkoordinaten,
Bewegung in der Ebene, G-Code und ein erstes Python-Programm. Der Arm zeichnet
mit einem Fineliner, schiebt einen Ball auf eine Torwand, und seine
Wiederholbarkeit lässt sich mit einer Messuhr messen. Die ganze Mechanik sind
sechs Druckteile, zwei Lagergrössen, ein Riemen und zwei Motoren.

| Zeichnen | Torwand | Wiederholbarkeit |
|---|---|---|
| ![Weisser Scara zeichnet mit einem Fineliner im Stifthalter am Ende des Unterarms](doc/images/stift_zeichnen.jpg) | ![Aufsicht: der Arm schiebt einen Ball auf eine Torwand](doc/images/torwand_a.jpg) | ![Messuhr an der Hand des Unterarms](doc/images/messuhr.jpg) |

Unterrichtsmaterial (Schüleranleitung, Lehrerinfo mit Lösungen) gehört zum
Software-Projekt **appRobotScara** (siehe [Software](#software)).

## Aufbau und Funktion

- **Glieder.** Oberarm und Unterarm sind je 147.5 mm lang (Achse zu Achse);
  Reichweite 295 mm.
- **Antrieb.** Zwei Nema14-Pancake-Schrittmotoren sitzen im Sockel. Jeder
  trägt ein Ritzel mit 10 Zähnen (Modul 0.5), das ein gedrucktes Zahnrad mit
  140 Zähnen treibt: Übersetzung 14.
- **Achse X: Oberarm.** Das Zahnrad ist Teil der gedruckten Zahnradwelle, die
  den Oberarm dreht.
- **Achse Z: Unterarm.** Die zweite Zahnradwelle trägt eine gedruckte
  Riemenscheibe HTD 5M mit 31 Zähnen. Ein geschlossener Zahnriemen HTD 5M,
  450 mm (90 Zähne), 10 mm breit, läuft dem Oberarm entlang zu einer zweiten
  Scheibe mit 31 Zähnen, die im Unterarm mitgedruckt ist.
- **Winkel gegen die Grundlinie.** Weil der Z-Motor im Sockel sitzt und über
  den Riemen treibt, behält der Unterarm seine Ausrichtung im Raum, wenn nur X
  fährt. Beide Motorwinkel werden darum gegen dieselbe Grundlinie gemessen,
  nicht gegeneinander; die Vorwärtsrechnung bleibt kurz:
  x = 147.5 (cos X + cos Z), y = 147.5 (sin X + sin Z).
- **Lager.** Der Oberarm dreht im Sockel auf einem Lager 6810
  (50 × 65 × 7 mm). Vier Lager 6704 (20 × 27 × 4 mm): zwei am Ellbogen, eines
  im Oberarm, wo die Zahnradwelle austritt, eines zwischen Zahnradwelle und
  Sockel.

![CAD-Rendering des Zusammenbaus](doc/images/scara_render.png)

Es gibt keine Endschalter: Die Schülerinnen und Schüler drehen den Arm von
Hand in die Grundstellung und setzen dann die Position auf null zurück. Der
Controller fährt genau das, was man ihm sagt (370° sind 370°), und der Arm
kann hinter dem Sockel am eigenen Gehäuse anstossen. Sockel mit
doppelseitigem Klebeband auf dem Tisch fixieren (eine Zwinge geht auch);
sonst wandert der Arm, und Messungen sind wertlos.

## Teileliste

Kurzfassung von [`bom/bom.csv`](bom/bom.csv); die CSV ist massgebend und
enthält Bemerkungen, Bezugsquellen und Preise (Preise grösstenteils noch
offen).

| Id | Teil | Anz. | Bemerkung |
|---|---|---|---|
| S01 | Sockel | 1 | gedruckt, `mechanics/ScaraRobot_01_Base` |
| S02 | Zahnradwelle (140 Z, Modul 0.5) | 1 | gedruckt, `mechanics/ScaraRobot_02_GearShaft` |
| S03 | Riemenscheibe HTD 5M, 31 Z | 1 | gedruckt, `mechanics/ScaraRobot_03_Pulley`, sitzt auf der Zahnradwelle |
| S04 | Oberarm | 1 | gedruckt, `mechanics/ScaraRobot_04_FirstArm`, 147.5 mm |
| S05 | Unterarm | 1 | gedruckt, `mechanics/ScaraRobot_05_SecondArm`, 147.5 mm, Scheibe 31 Z mitgedruckt |
| S06 | Schraube Unterarm | 1 | gedruckt, `mechanics/ScaraRobot_06_SecondArmScrew` |
| S07 | Deckel Sockel | 1 | gedruckt, `mechanics/ScaraRobot_07_BaseCover`, wird in den Sockel eingeklickt |
| S08 | Stifthalter | 1 | gedruckt, `mechanics/ScaraRobot_08_PenHolder`, Beispiel; eigene Entwürfe erwünscht |
| P01 | Schrittmotor Nema14 Pancake mit Ritzel 10 Z | 2 | z. B. 36 mm runder Pancake 6BYG1204-A-6QHT (bis 2.6 A), betrieben mit 1.2 A |
| P02 | Zahnriemen HTD 5M, geschlossen, 450-5M (90 Z), 10 mm breit | 1 | am Gerät bestätigt |
| P03 | Rillenkugellager 6704-2RS, 20 × 27 × 4 | 4 | 2 Ellbogen, 1 Oberarm, 1 Zahnradwelle/Sockel |
| P05 | Rillenkugellager 6810-2RS, 50 × 65 × 7 | 1 | Oberarm im Sockel |
| P06 | Senkkopfschraube M3 × 6, Innensechskant (ISO 10642) | 4 | Motoren an den Sockel, 2 je Motor |
| P07 | Controller-Board hardware3Driver | 1 | eigenes Projekt, siehe unten |
| P08 | Motorkabel | 2 | 12 cm, Molex PicoBlade 1.25 mm auf 4-polig 1.5 mm, fertig konfektioniert, siehe hardware3Driver doc/02 |
| P09 | USB-C-PD-Triggerboard, fest 12 V | 1 | 20-V-Variante geht ebenfalls |
| P10 | USB-C-Netzteil mit Power Delivery (Laptop-Netzteil) | 1 | 12 V × 3 A genügt |
| P11 | Litze 2-adrig, rot/schwarz, kurz | 1 | Triggerboard zum Controller-Board, gelötet |
| P12 | Gewindestift (Madenschraube) M3, Innensechskant (ISO 4026) | 1 | sichert die Riemenscheibe auf der Zahnradwelle; Länge unkritisch, z. B. M3 × 12; eine beliebige längere M3-Schraube geht auch |

Druckteile aus PLA, typisch 0.15 mm Schichthöhe und 15 % Füllung.

## Elektronik und Firmware

Der Controller ist das Board **hardware3Driver** (ESP32 + 3 × TMC2209, läuft
mit dem unveränderten [FluidNC](https://github.com/bdring/FluidNC)). Es ist
dasselbe Board wie im grösseren Arm MakerArm 7M; der Scara verwendet ein
Board mit den Achsen **X** (Oberarm) und **Z** (Unterarm), Y bleibt frei.
Bestellen des Boards, Flashen von FluidNC und die Motorkabel sind dort
beschrieben: <https://github.com/ChKendel/hardware3Driver>, Release v1.0.0
archiviert als DOI [10.5281/zenodo.24739404](https://doi.org/10.5281/zenodo.24739404).

Die FluidNC-Konfiguration des Scara ist
[`firmware/scara_xz.yaml`](firmware/scara_xz.yaml). FluidNC behandelt die
Gelenke als Längenachsen, «mm» bedeutet also Grad: 200 Schritte ×
Übersetzung 14 × 32 Mikroschritte / 360 = 248.888 Schritte je Grad. Der
Vorschub F ist darum in Grad pro Minute. Datei als `config.yaml` über die
FluidNC-Weboberfläche hochladen, WLAN mit `$Sta/SSID=...` und
`$Sta/Password=...` setzen.

Auf dem Board sitzt ein Lagesensor LIS2DH12. Er sieht Drehungen um senkrechte
Achsen nicht, und der Scara macht nichts anderes; er wird hier nicht
verwendet.

## Stromversorgung

Ein USB-C-PD-Triggerboard, fest auf 12 V (die 20-V-Variante geht ebenfalls),
an einem normalen USB-C-Laptop-Netzteil. Der Ausgang des Triggerboards ist
über eine kurze 2-adrige Litze direkt ans Controller-Board gelötet. Mit 5 V
laufen die Motoren, aber schwach, und bleiben bei mittlerem Vorschub hängen.

## Zusammenbau

![Explosionsdarstellung des Zusammenbaus mit roten Nummern 1 bis 5](doc/images/zusammenbau_schritte.png)

*Explosionsdarstellung des Zusammenbaus; die roten Nummern 1–5 geben die Reihenfolge der Montage an (auch als `doc/images/zusammenbau_schritte.svg`).*

**Die Lage des Riemens ist wichtig.** Riemen so montieren, dass Z = 0 den
Unterarm in Verlängerung des Oberarms stellt. Das Unterrichtsmaterial geht
von dieser Grundstellung «ausgestreckt = 0/0» aus; nach dem Einschalten Arm
ausstrecken und die Position auf null zurücksetzen.

Schritt-für-Schritt-Anleitung (Sockel vorbereiten, Zusammenbau im
Unterricht): [`doc/assembly.de.md`](doc/assembly.de.md).

## Software

- **appRobotScara**: Webseite mit Jog-Knöpfen und G-Code-Feld sowie die
  Python-Klasse `Robot` (`python/robot.py`) mit `gotoMotorXZ`, `gotoCoordXY`
  und `position`, für den Laptop der Schülerinnen und Schüler.
  Schüleranleitung und Lehrerinfo liegen in jenem Projekt.
- `legacy/`: ältere Software, darunter die früheren Python-Skripte, die
  direkt per WebSocket mit FluidNC sprachen; zum Nachschlagen behalten, nicht
  mehr gepflegt ([`legacy/README.md`](legacy/README.md)).

## Ordnerübersicht

| Ordner | Inhalt |
|---|---|
| `mechanics/` | Fusion 360 (`.f3d` je Teil, `.f3z` Baugruppe), STL und 3MF der Druckteile, STEP für einige davon |
| `firmware/` | FluidNC-Konfiguration `scara_xz.yaml` |
| `bom/` | Teileliste `bom.csv` |
| `doc/images/` | Fotos und Zeichnungen |
| `legacy/` | ältere Software, siehe oben |
| `LICENSES/` | Lizenztexte |
| `CHANGELOG.md`, `CITATION.cff` | Versionen; Zitierdaten (GitHub «Cite this repository», Zenodo) |

## Lizenzen

Copyright Christoph Kendel. Alle Fotos vom Autor. Einzelheiten in
[`LICENSE`](LICENSE), volle Texte in `LICENSES/`.

| Was | Lizenz |
|---|---|
| Mechanik (`mechanics/`) | CERN-OHL-W-2.0 |
| FluidNC-Konfiguration und Skripte (`firmware/`, `legacy/`) | GPL-3.0-or-later |
| Dokumentation, Zeichnungen, Fotos (`README*`, `doc/`, `InfoMaterial/`) | CC BY 4.0 |

Quellort: <https://github.com/ChKendel/hardwareScara>. Nach CERN-OHL-W
Abschnitt 4.1 muss diese Adresse an Hardware, die aus diesen Quellen gebaut
wird, sichtbar bleiben.

## Zitieren

Kendel, C. (2026). *hardwareScara: 3D-printed two-motor SCARA arm for the
classroom* (v1.0.0) [Physical object]. Zenodo. <https://doi.org/10.5281/zenodo.24749340>

Die DOI <https://doi.org/10.5281/zenodo.24749339> zeigt immer auf die neuste
Version. Maschinenlesbar: [`CITATION.cff`](CITATION.cff) (GitHub «Cite this
repository»). Die OSHWA-Zertifizierung ist beantragt.
