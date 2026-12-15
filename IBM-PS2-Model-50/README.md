# IBM PS/2 Model 50 (8550)

Micro-Channel-PC, seit 20–30 Jahren nicht mehr in Betrieb. Geplant als Twinax-Konsole für die [AS/400 9404](../IBM-AS400-9404/).

**Stand 15.12.2026:** Dokumentation vor dem ersten Einschalten. Ein HP dc7900 mit Debian und internem Diskettenlaufwerk dient zum Lesen und Schreiben der Disketten (Referenzdiskette, Treiber).

## Systemübersicht

| Merkmal | Wert |
|---|---|
| Typ | IBM Personal System/2 Model 50, Type 8550-021 (Label am Chassis: TYPE 8550-021, BK55-0093531) |
| Hersteller | IBM U.K. Ltd., Greenock, Scotland; © 1981, 1987 |
| Seriennummer | Label „TYPE BK“, MH13762(N), BK55-0093531 |
| Stromaufnahme | 100–125 V~ 2,7 A / 200–240 V~ 1,4 A, 50/60 Hz, GS-Zeichen |
| Front | 3,5-Zoll-Diskettenlaufwerk 1,44 MB, leerer Laufwerksschacht, Netzschalter, Betriebs- und Festplatten-LED |
| Rückseite | Schlüsselschalter (Gehäuse), 2× PS/2 (Tastatur/Maus), seriell (DB25), parallel (DB25), VGA (DB15); 3 Slotblenden für Micro-Channel-Karten |
| Zustand außen | leichte Rostflecken an Deckel und Rückwand, sonst vollständig |

## Inventar

| Nr. | Teil | Kennzeichnung | Einbauort | Stand |
|---|---|---|---|---|
| 1 | Festplatte 20 MB (ST-506) | IBM P/N 90X6806, Type 30, Modell WD-325N, MLC A07282, Made by IBM Japan, Barcode B1 AA1 310704, Frontaufkleber N000462362, Kartenrandstecker (50 Pol) mit Schlitten und Abschirmblech, rote Aktivitäts-LED vorne | Festplattenschacht über der Hauptplatine | ungeprüft (Stiction-Gefahr) |
| 2 | 3,5-Zoll-Diskettenlaufwerk 1,44 MB | ALPS DFL713A01A, IBM P/N 90X6766, EC A58560, Barcode B1BA0 549220, 12 V 0,25 A / 5 V 0,2 A; Jumper DS 0–3 und TP; Platine PY237E | Front links | **defekt**: Kopfschlitten-Schrittmotor bewegte sich nicht (Bootversuch scheitert nach wenigen Seeks), beim Zerlegen am 15.12.2026 beide Flexkabel der Köpfe abgerissen |
| 3 | 3Com EtherLink/MC TP (Netzwerkkarte, 10BASE-T + AUI) | © 1990 3Com, Rev. G, ASICs 6408-01 (1989), Label 3AFS0966 ELMCTP, Made in U.S.A. | Micro-Channel-Steckplatz, Blende mit RJ45 und DB15 | ungeprüft |
| 4 | 5.25" External Diskette Drive Adapter/A | ASM 72X6753 / FRU 72X6758, Platine PY276A, FCC ID ANO9SA4869002, Made in Japan, Barcode B1BD0348898; Treiber MC3487P (J8822), DC-37-Buchse P3, Flachbandanschluss P2 | Micro-Channel-Steckplatz, Blende mit DC-37 | ungeprüft |
| 5 | Laufwerks-Anschlussplatine („B“-Schacht) für Nr. 4 | IBM ASM P/N 72X6755, Aufdruck GEB-2294V-0 S, Barcode B1BC0348901, Aufkleber „TAB austria“, im ALPS-Laufwerksrahmen mit Klarsichtabdeckung | rechter Laufwerksschacht (leer von vorne) | ungeprüft |
| 6 | 5250 Emulation Adapter/MC | 69X6283 | nicht eingebaut (die drei Steckplätze belegen Nr. 3, 4 und 9) | Kabel 69X6287 und Software fehlen |
| 7 | Netzteil | Model No. AA13620, IBM P/N 6278214, E.C. A58568, Serial 620047800, Datum B8749, Made in UK; Eingang 100–125 V 3 A / 200–240 V 1,5 A, 50/60 Hz; 50-poliger Stecker (Pin 1 −12 V, Pins 3–13 ungerade +12 V, Pins 15–47 ungerade +5 V, Pins 2–48 gerade Masse, Pin 49 System Status, Pin 50 Power Good); zusätzlich Label 55 DBO 246159 | rechts | ungeprüft |
| 10 | Hauptplatine (Planar) | Label 90X9151 18500132 55, Seriennummer 2035911 0407; vier MCA-Steckplätze J10–J13; BIOS in vier Intel-EPROMs D27256 (ZM13–ZM16) mit IBM-Etiketten 90X7420, 90X7423, 90X7426, 90X7429 (datiert 30.11./7.12.1987); Diskettencontroller NEC D765AC; Sicherung 250 V / 3 A auf der Platine; handschriftliche Aufkleber auf zwei Chips („CPU“, „P GU“); Leiterplatten-Aufdruck Unterseite 90X6866 01 C, © IBM Corp. 1987; Videospeicher 8 × Hitachi 50464CP-12 (Datum 8744); steckt mit verzinnter Kartenrandleiste direkt in der 50-poligen Netzteilbuchse | Chassisboden | ungeprüft (Netzteilkontakte leicht angelaufen, vor dem Einschalten reinigen) |
| 11 | Arbeitsspeicher | 2 Speichermodule mit je 9 × OKI M41256A (256K × 1); daneben 4 unbestückte Positionen „SPARE“; Gesamtgröße zeigt der Selbsttest (Model 50: 1 MB ab Werk) | Hauptplatine, hinten rechts | ungeprüft |
| 12 | Lüfter | ASSY NO 90X6680, EC A58505, Vendor Code 7810, Date Code 5787 (handschriftlich) | vorne mittig, über der Hauptplatine | ungeprüft (verstaubt, reinigen) |
| 13 | Laufwerksträger | Stempel 72X6832, mit Lautsprecher und Batteriehalter | über der Hauptplatine | — |
| 14 | Gehäuserahmen hinten | Stempel P.N. 90X8153 (überstempelt), Datumsstempel 30 NOV 1987, 15 DEC 1987, 17 DEC 1987 | Rückwand | — |
| 9 | Festplattenadapter ST-506 (MFM), Micro Channel | FRU P/N 90X8642, Aufdruck 6127881B (spätere Ausführung, Original beim 8550-021), Platine Rückseite 71009345B; 50-polige Kartenrandbuchse J1 für die Festplatte, Intel 8051 als Controller, MC3486P | Micro-Channel-Steckplatz | ungeprüft |
| 8 | Batterie (Uhr/CMOS) | Varta Photo Special CR-P2, Lithium 6 V, Made in Japan; kein Original, wurde also schon einmal getauscht; kein Auslaufen sichtbar | Halter am Lautsprecher, vorne links | Spannung messen, ggf. ersetzen (CR-P2 ist weiterhin erhältlich) |

Offen: Zuordnung der Karten zu den Steckplätzen J10–J13. Datumsstempel im Gehäuse: 30.11., 15.12. und 17.12.1987.

## Fotos

![Front](fotos/01-front.jpg)

![Rückseite mit Anschlüssen und drei Karten](fotos/02-rueckseite.jpg)

![Typenschild Type 8550](fotos/03-typenschild-8550.jpg)

![Seriennummer-Label](fotos/04-seriennummer-label.jpg)

![Innenansicht: Karten links, Festplatte Mitte, Diskettenlaufwerk und Anschlussplatine vorne, Netzteil rechts](fotos/05-innenansicht.jpg)

![Festplatte WD-325N, P/N 90X6806, 20 MB](fotos/06-festplatte-wd-325n-90X6806.jpg)

![3Com EtherLink/MC TP](fotos/07-3com-etherlink-mc-tp.jpg)

![3Com EtherLink/MC TP Rückseite mit Label](fotos/08-3com-etherlink-mc-tp-rueckseite.jpg)

![Diskettenadapter 72X6758](fotos/10-diskette-adapter-72X6758.jpg)

![Diskettenadapter 72X6758 gesamt, Platine PY276A](fotos/11-diskette-adapter-72X6758-gesamt.jpg)

![Laufwerksbänke von vorne, Label TYPE 8550-021](fotos/12-laufwerksbaenke-front-8550-021.jpg)

![Diskettenlaufwerk Unterseite, P/N 90X6766](fotos/13-diskettenlaufwerk-90X6766-unterseite.jpg)

![Diskettenlaufwerk ALPS DFL713A01A](fotos/14-diskettenlaufwerk-alps-dfl713a01a.jpg)

![Diskettenlaufwerk Oberseite](fotos/15-diskettenlaufwerk-oberseite.jpg)

![Diskettenlaufwerk Seite mit Barcode](fotos/16-diskettenlaufwerk-seite-barcode.jpg)

![Diskettenlaufwerk Rückseite mit Platinenstecker](fotos/17-diskettenlaufwerk-rueckseite.jpg)

![Batterie Varta CR-P2 6 V](fotos/18-batterie-varta-cr-p2.jpg)

![Anschlussplatine 72X6755 Rückseite](fotos/19-anschlussplatine-72X6755-rueckseite.jpg)

![Anschlussplatine 72X6755 im Laufwerksrahmen](fotos/20-anschlussplatine-72X6755-vorderseite.jpg)

![Festplattenadapter 90X8642 (6127881B) und Festplatte WD-325N](fotos/21-festplattenadapter-90X8642-und-festplatte.jpg)

![Festplattenadapter Rückseite und Festplatte Unterseite im Schlitten](fotos/22-festplattenadapter-und-festplatte-unterseite.jpg)

![Festplatte Front mit LED, Aufkleber N000462362](fotos/23-festplatte-front-led-N000462362.jpg)

![Chassis ohne Laufwerke: Hauptplatine links, Netzteil rechts](fotos/24-chassis-ohne-laufwerke-planar-netzteil.jpg)

![Lüfter 90X6680](fotos/25-luefter-90X6680.jpg)

![Laufwerksträger 72X6832 von unten](fotos/26-laufwerkstraeger-72X6832.jpg)

![Hauptplatine Übersicht](fotos/27-hauptplatine-uebersicht.jpg)

![Netzteil-Typenschild AA13620 / 6278214 und Speichermodule](fotos/28-netzteil-typenschild-und-speicher.jpg)

![Hauptplatine gesamt](fotos/29-hauptplatine-gesamt.jpg)

![BIOS-EPROMs 90X7420–90X7429](fotos/30-bios-eproms-90X7420-7429.jpg)

![Hauptplatinen-Label 90X9151](fotos/31-hauptplatine-label-90X9151.jpg)

![Gehäuserahmen mit Stempel 90X8153 und Datumsstempeln Nov./Dez. 1987](fotos/32-chassis-stempel-90X8153-dez-1987.jpg)

![Hauptplatine Unterseite, Aufdruck 90X6866](fotos/33-hauptplatine-unterseite-90X6866.jpg)

![Netzteil-Kontaktleiste der Hauptplatine und Videospeicher](fotos/34-hauptplatine-netzteilkontakte-vram.jpg)

![Netzteil-Kontaktleiste Unterseite](fotos/35-hauptplatine-netzteilkontakte-unterseite.jpg)

![Netzteil mit 50-poliger Buchse für die Hauptplatine](fotos/36-netzteil-buchse-50-polig.jpg)

![Chassisboden mit Erdungskontakten (Drahtgestrick) für die Hauptplatine](fotos/37-chassisboden-erdungskontakte.jpg)

## Hinweise zur 5250-Karte


- Die frühen Versionen 69X6282, 69X6283 und 69X6292 haben laut ardent-tool bekannte Probleme in 95xx-Systemen (Ersatz dort: 69X6294); das Model 50 ist davon nicht betroffen.
- Mögliche Software: IBM Enhanced 5250 Emulation Program, PC Support/400 (Workstation Function). Ob sie mit der frühen Karte laufen, ist noch offen.
- Das Kabel zur Twinax-Box ist vermutlich passiv (zwei Adern plus Schirm); die Belegung muss an der Karte noch ermittelt werden. Am Leitungsende ist eine Terminierung nötig.
- Für die Konfiguration wird die Referenzdiskette des PS/2 und die passende ADF-Datei der Karte benötigt.

## Testprotokoll

| Datum | Aufbau | Ergebnis |
|---|---|---|
| 15.12.2026 | Hauptplatine, Laufwerks-Anschlussplatine, Lüfter; keine Karten, keine Laufwerke; Glühlampe in Serie | Lampen schwach, Lüfter läuft, LED blinkt; Netzteil und Hauptplatine nehmen normal Strom auf |
| 15.12.2026 | wie oben, mit VGA-Monitor; ohne Glühlampe (mit Lampe reichte die Leistung nicht) | Selbsttest: **1024 KB OK**, Fehler 301 (Tastatur), 601 (Diskette, kein Laufwerk), 161 (Batterie leer), 163 (Datum/Uhrzeit nicht gesetzt) |
| 15.12.2026 | mit Diskettenlaufwerk, Reference Disk v1.08 (rf5060a.img, unter Linux geschrieben und mit cmp geprüft) | 161, 163, zwei Pieptöne, Laufwerk macht nur wenige Seeks und gibt auf; Schlitten-Schrittmotor bewegt sich nicht. Beim Zerlegen Flexkabel der Köpfe abgerissen |

![Erster Selbsttest: 1024 KB OK, 301, 601, 161, 163](fotos/38-erster-post-1024kb-301-601-161-163.jpg)

![Diskettenlaufwerk Platine PY237E mit Kopfschlitten](fotos/39-diskettenlaufwerk-platine-py237e-kopfschlitten.jpg)

![Kopfschlitten mit abgerissenem Flexkabel](fotos/40-kopfschlitten-flexkabel-gerissen.jpg)

![Kopfschlitten Detail](fotos/41-kopfschlitten-flexkabel-gerissen-detail.jpg)

## Vor dem ersten Einschalten

- Netzteil zuerst über einen Glühbirnen-Vorschalttester einschalten.
- Batterie bzw. Uhrenbaustein auf ausgelaufene Zellen prüfen.
- Festplatte: Gefahr von „Stiction“; möglichst vorher ein Abbild ziehen.

## Disketten unter Linux

Lesen alter Disketten mit `ddrescue` (Mapfile erlaubt Wiederholungen nur an fehlerhaften Stellen):

```
sudo ddrescue -d -n /dev/fd0 diskette.img diskette.map
```

```
sudo ddrescue -d -r3 /dev/fd0 diskette.img diskette.map
```

Schreiben eines Abbilds (z. B. Referenzdiskette, RAW-IMA-Format von ardent-tool) und Kontrolle:

```
sudo dd if=REFDISK.IMA of=/dev/fd0 bs=512 conv=sync status=progress
```

```
sudo cmp REFDISK.IMA /dev/fd0
```

Referenzdiskette für das 8550: Model 50/60 Reference Disk v1.08 (rf5060a), siehe [ardent-tool 8550](https://ardent-tool.com/8550/Planar.html).

## Quellen

- [ardent-tool: 5250 Emulation Adapter/A](https://www.ardent-tool.com/comms/5250.html)
- [ardent-tool: 8550 HDD Adapters](https://ardent-tool.com/8550/HDD_Adapters.html)
- [ardent-tool: Known Problems (System 36/38 Emulation Adapter)](http://www.ardent-tool.com/trouble/Problems.html)
- [Computing History: IBM MCA 5.25" 360KB External Diskette Adapter](https://www.computinghistory.org.uk/det/46123/IBM-MCA-5-25-360KB-External-Diskette-Adapter/)
