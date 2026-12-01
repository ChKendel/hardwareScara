# Assembly

*Deutsche Fassung: [assembly.de.md](assembly.de.md)*

Two parts. Part A prepares the base once (teacher or workshop: motors,
electronics, lid). Part B is the mechanical assembly that students do in
class; its purpose is to show how simply the parts fit together. Part numbers
(S.., P..) refer to [`../bom/bom.csv`](../bom/bom.csv).

![Parts of two kits (white and green) in the case: base with 6810 bearing, arms, gear shafts, pulley](images/bauteile_koffer.jpg)

## Part A: preparing the base (once)

Needed: base S01, 2 motors P01 with motor cables P08, 4 countersunk screws
M3 × 6 P06,
controller board hardware3Driver P07, USB-C PD trigger board 12 V P09,
two-core wire P11, base cover S07, soldering iron, hot glue, 2 mm hex key.

1. Plug a motor cable into each motor and feed the cables through the
   base.
2. Screw the motors to the base, 2 countersunk screws M3 × 6 per motor
   (ISO 10642, hex socket). Do not use longer
   screws: the pancake motor's threads are only 3–4 mm deep.
3. Solder the two wires (plus, minus) to the output of the USB-C PD trigger
   board.
4. Solder the other ends of the two wires to the supply of the
   hardware3Driver board. Check polarity before powering up.
5. Plug the motor cables into the board: the **upper** motor on **X**, the
   **lower** motor on **Z** (connectors X2 and Z2). The lower motor is the one
   with the pinion pointing down.
6. Fix the USB-C PD trigger board with hot glue so the socket cannot be
   pushed in.
7. Click the base cover S07 (`mechanics/ScaraRobot_07_BaseCover`) into
   place. The base is finished.

![Base from below: the lower motor (Z) with its pinion pointing down, fixed with two screws; behind it the second motor and the large bearing](images/sockel_unten_motor_z.jpg)

*Step 2, from below: the lower motor (Z) with the pinion pointing down.*

![Side view of the base: the USB-C socket at the front, next to it a motor with its connector and cable; top left the board compartment with cables](images/sockel_usbc_und_motorstecker.jpg)

*Steps 3 and 6: USB-C socket at the front of the base, motor with cable beside it.*

![Base from above with the cover open: the hardware3Driver board in its compartment, motor cables in the connectors, the supply wire from the USB-C trigger board led around the board on the left; on the right the large bearing seat, bottom right the pinion of the upper motor](images/sockel_board_offen_oben.jpg)

*Steps 4 and 5: board in its compartment, motor cables plugged in, supply wire led around the board.*

![The base cover with ventilation slots held in front of the board compartment](images/sockel_deckel_einklicken.jpg)

*Step 7: clicking the cover in.*

![The finished base, seen from the front at an angle](images/sockel_fertig_schraeg.jpg)

*The finished base.*

Never plug or unplug a motor cable while the board is powered; a TMC2209
driver whose motor is disconnected under power can burn out. If you use a
motor other than the one in the parts list, check the coil assignment at the
motor connector first (hardware3Driver doc/02, "Motorkabel").

Firmware: the board runs the unmodified FluidNC. Ordering, flashing and the
web UI are described in <https://github.com/ChKendel/hardware3Driver>
(doc/02–04). The Scara's configuration is
[`../firmware/scara_xz.yaml`](../firmware/scara_xz.yaml); upload it as
`config.yaml` and set Wi-Fi with `$Sta/SSID=...` and `$Sta/Password=...`.

## Part B: assembling the arm (in class)

Needed: the prepared base, gear shaft S02, upper arm S04, pulley S03, belt
P02, forearm S05, forearm screw S06, pen holder S08, double-sided tape. The
bearings (P03, P05) are already pressed into the parts.

![Exploded view with the red numbers 1 to 5, the order of assembly](images/zusammenbau_schritte.png)

1. **Gear shaft.** Push the gear shaft (forearm drive) from below through
   the base.
2. **Upper arm.** Set the upper arm onto the base and click it in so that the
   gear engages the motor pinion.
3. **Pulley.** Screw the pulley onto the gear shaft. Tighten it well: the
   rotation can loosen the thread later. An M3 set screw (P12) or any longer
   M3 screw, e.g. M3 × 12, secures the pulley on the shaft; for first trials
   it works without.
4. **Belt and forearm.** Lay the belt over the pulley and hook the forearm in
   so that the belt is tensioned afterwards. Place the belt so that **Z = 0
   puts the forearm in line with the upper arm** (home position "stretched
   out = 0/0").
5. **Lock nut.** Screw on the forearm screw (lock nut).

Then: put the pen holder S08 (`mechanics/ScaraRobot_08_PenHolder`) into
the end of the forearm. That file is an example; the pen holder is a good
first design task for students: draw your own, print it, try it. Fix the base
to the table with double-sided tape.

There are no end stops. After switching on, turn the arm by hand into the
home position (both links stretched out in a line) and reset the position to
zero in the control software. Repeat this after any lost steps (stuttering,
collision).

![The assembled arm](images/scara_arm.jpg)

## Taking it apart

Reverse order: unscrew the lock nut, unhook the forearm and belt, unscrew
the pulley, lift off the upper arm, pull the gear shaft out downwards. The
base with motors and electronics stays assembled.
