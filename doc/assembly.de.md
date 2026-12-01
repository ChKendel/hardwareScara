# Zusammenbau

*English version: [assembly.md](assembly.md)*

Zwei Teile. Teil A bereitet den Sockel einmalig vor (Lehrperson oder
Werkstatt: Motoren, Elektronik, Deckel). Teil B ist der mechanische
Zusammenbau, den die Schülerinnen und Schüler im Unterricht machen; er soll
zeigen, wie einfach die Elemente zusammenhängen. Teilenummern (S.., P..)
beziehen sich auf [`../bom/bom.csv`](../bom/bom.csv).

![Teile zweier Bausätze (weiss und grün) im Koffer: Sockel mit Lager 6810, Arme, Zahnradwellen, Riemenscheibe](images/bauteile_koffer.jpg)

## Teil A: Sockel vorbereiten (einmalig)

Benötigt: Sockel S01, 2 Motoren P01 mit Motorkabeln P08, 4 Senkkopfschrauben
M3 × 6 P06, Controller-Board hardware3Driver P07, USB-C-PD-Triggerboard 12 V
P09,
2-adrige Litze P11, Deckel S07, Lötkolben, Heissleim, Inbusschlüssel 2 mm.

1. Je ein Motorkabel an die Motoren stecken und die Kabel durch den Sockel
   einfädeln.
2. Motoren festschrauben, 2 Senkkopfschrauben M3 × 6 je Motor (ISO 10642,
   Innensechskant). Keine längeren Schrauben:
   das Gewinde im Pancake-Motor ist nur 3–4 mm tief.
3. Die zwei Litzen (plus, minus) an den Ausgang des USB-C-PD-Triggerboards
   löten.
4. Die anderen Enden der zwei Litzen an die Versorgung des Boards
   hardware3Driver löten. Polung vor dem Einschalten prüfen.
5. Motorkabel ins Board stecken: der **obere** Motor auf **X**, der
   **untere** Motor auf **Z** (Stecker X2 und Z2). Der untere Motor ist der
   mit dem Ritzel nach unten.
6. USB-C-PD-Triggerboard mit Heissleim festkleben, damit die Buchse nicht
   hineingedrückt werden kann.
7. Deckel S07 (`mechanics/ScaraRobot_07_BaseCover`) einklicken. Damit ist
   der Sockel fertig.

![Sockel von unten: der untere Motor (Z) mit Ritzel nach unten, mit zwei Schrauben befestigt; dahinter der zweite Motor und das grosse Lager](images/sockel_unten_motor_z.jpg)

*Schritt 2, von unten: der untere Motor (Z) mit dem Ritzel nach unten.*

![Seitenansicht des Sockels: vorne die USB-C-Buchse, daneben ein Motor mit Stecker und Kabel; oben links der Board-Schacht mit Kabeln](images/sockel_usbc_und_motorstecker.jpg)

*Schritte 3 und 6: USB-C-Buchse vorne im Sockel, daneben ein Motor mit Kabel.*

![Sockel von oben mit offenem Deckel: das Board hardware3Driver im Schacht, Motorkabel in den Steckern, die Versorgungslitze vom USB-C-Triggerboard links ums Board geführt; rechts der grosse Lagersitz mit Lager, unten rechts das Ritzel des oberen Motors](images/sockel_board_offen_oben.jpg)

*Schritte 4 und 5: Board im Schacht, Motorkabel gesteckt, Versorgungslitze ums Board geführt.*

![Der Deckel mit Lüftungsschlitzen wird vor den Board-Schacht gesetzt](images/sockel_deckel_einklicken.jpg)

*Schritt 7: Deckel einklicken.*

![Der fertige Sockel, schräg von vorne](images/sockel_fertig_schraeg.jpg)

*Der fertige Sockel.*

Motorkabel nie unter Spannung ein- oder ausstecken; ein TMC2209, dessen
Motor im Betrieb abgezogen wird, kann durchbrennen. Bei einem anderen Motor
als dem in der Teileliste zuerst die Spulenbelegung am Motorstecker prüfen
(hardware3Driver doc/02, «Motorkabel»).

Firmware: Auf dem Board läuft das unveränderte FluidNC. Bestellen, Flashen
und Weboberfläche sind in <https://github.com/ChKendel/hardware3Driver>
beschrieben (doc/02–04). Die Konfiguration des Scara ist
[`../firmware/scara_xz.yaml`](../firmware/scara_xz.yaml); als `config.yaml`
hochladen, WLAN mit `$Sta/SSID=...` und `$Sta/Password=...` setzen.

## Teil B: Arm zusammenbauen (im Unterricht)

Benötigt: der vorbereitete Sockel, Zahnradwelle S02, Oberarm S04,
Riemenscheibe S03, Riemen P02, Unterarm S05, Schraube Unterarm S06,
Stifthalter S08, doppelseitiges Klebeband. Die Lager (P03, P05) sitzen schon
in den Teilen.

![Explosionsdarstellung mit den roten Nummern 1 bis 5, der Reihenfolge der Montage](images/zusammenbau_schritte.png)

1. **Zahnradwelle.** Die Zahnradwelle (Antrieb des Unterarms) von unten
   durch den Sockel schieben.
2. **Oberarm.** Den Oberarm auf den Sockel setzen und einklicken, so dass das
   Zahnrad am Ritzel des Motors einhakt.
3. **Riemenscheibe.** Die Riemenscheibe auf die Zahnradwelle schrauben. Fest
   anziehen: Die Drehbewegung kann das Gewinde später öffnen. Eine
   Madenschraube M3 (P12) oder eine beliebige längere M3-Schraube, z. B.
   M3 × 12, sichert die Scheibe auf der Welle; für erste Versuche geht es
   auch ohne.
4. **Riemen und Unterarm.** Den Riemen über die Riemenscheibe legen und den
   Unterarm so einhaken, dass der Riemen danach gespannt ist. Riemen so
   auflegen, dass **Z = 0 den Unterarm in Verlängerung des Oberarms stellt**
   (Grundstellung «ausgestreckt = 0/0»).
5. **Gegenmutter.** Die Schraube Unterarm (Gegenmutter) anschrauben.

Danach: Stifthalter S08 (`mechanics/ScaraRobot_08_PenHolder`) am Ende des
Unterarms einsetzen. Diese Datei ist ein Beispiel; der Stifthalter ist eine
gute erste Entwurfsaufgabe für Schülerinnen und Schüler: selbst zeichnen,
drucken, ausprobieren. Sockel mit doppelseitigem Klebeband auf dem Tisch
fixieren.

Es gibt keine Endschalter. Nach dem Einschalten den Arm von Hand in die
Grundstellung drehen (beide Glieder gestreckt in einer Linie) und in der
Bedienung die Position auf null zurücksetzen. Nach Schrittverlusten
(Stottern, Anstossen) wiederholen.

![Der fertig zusammengebaute Arm](images/scara_arm.jpg)

## Zerlegen

Umgekehrte Reihenfolge: Gegenmutter abschrauben, Unterarm und Riemen
aushängen, Riemenscheibe abschrauben, Oberarm abheben, Zahnradwelle nach
unten herausziehen. Der Sockel mit Motoren und Elektronik bleibt zusammen.
