# IBM PS/2 Model 50 (8550)

Micro-Channel-PC, seit 20–30 Jahren nicht mehr in Betrieb. Geplant als Twinax-Konsole für die [AS/400 9404](../IBM-AS400-9404/).

## Karten

| Karte | Teilenummer | Funktion | Stand |
|---|---|---|---|
| 5250 Emulation Adapter/MC (System 36/38 Workstation Emulation Adapter/A, frühe Version, lang) | 69X6283 | Twinax-Anschluss, macht den PC zum 5250-Terminal | vorhanden, Kabel 69X6287 und Software fehlen |
| 5.25" External Diskette Drive Adapter/A | ASM 72X6753 / FRU 72X6758 | Anschluss eines externen 360-KB-Laufwerks (IBM 4869) über DC-37 | vorhanden |

![Diskettenadapter 72X6758](fotos/01-diskette-adapter-72X6758.jpg)

## Hinweise zur 5250-Karte

- Die frühen Versionen 69X6282, 69X6283 und 69X6292 haben laut ardent-tool bekannte Probleme in 95xx-Systemen (Ersatz dort: 69X6294); das Model 50 ist davon nicht betroffen.
- Mögliche Software: IBM Enhanced 5250 Emulation Program, PC Support/400 (Workstation Function). Ob sie mit der frühen Karte laufen, ist noch offen.
- Das Kabel zur Twinax-Box ist vermutlich passiv (zwei Adern plus Schirm); die Belegung muss an der Karte noch ermittelt werden. Am Leitungsende ist eine Terminierung nötig.
- Für die Konfiguration wird die Referenzdiskette des PS/2 und die passende ADF-Datei der Karte benötigt.

## Vor dem ersten Einschalten

- Netzteil zuerst über einen Glühbirnen-Vorschalttester einschalten.
- Batterie bzw. Uhrenbaustein auf ausgelaufene Zellen prüfen.
- Festplatte: Gefahr von „Stiction“; möglichst vorher ein Abbild ziehen.

## Quellen

- [ardent-tool: 5250 Emulation Adapter/A](https://www.ardent-tool.com/comms/5250.html)
- [ardent-tool: Known Problems (System 36/38 Emulation Adapter)](http://www.ardent-tool.com/trouble/Problems.html)
- [Computing History: IBM MCA 5.25" 360KB External Diskette Adapter](https://www.computinghistory.org.uk/det/46123/IBM-MCA-5-25-360KB-External-Diskette-Adapter/)
