# IBM AS/400 9404 (S/N 44-02710) – Restaurierung

Restaurierung einer IBM AS/400 Typ 9404 von 1988 (CISC/IMPI, B-Serie, ausgeliefert mit OS/400 V1R1M0), die 10–15 Jahre im Keller stand. Dazu Teile einer zweiten, vor Jahren zerlegten 9404 (Modell E10, 1992).

**Stand 14.12.2026:** Stromversorgung, Prozessor, Speicher, MFIOP und Platten funktionieren. Die Maschine lädt den Licensed Internal Code von der Ladequelle und wartet mit `A600 5004` auf die Konsole. Als Nächstes wird eine Twinax-Konsole benötigt (siehe [Nächste Schritte](#nächste-schritte)).

Inhalt: [Systemübersicht](#systemübersicht) · [Inventar](#inventar) · [Einzelteile im Detail](#einzelteile-im-detail) · [Testprotokoll](#testprotokoll) · [Platten sichern](#platten-unter-linux-sichern) · [Nächste Schritte](#nächste-schritte) · [Quellen](#quellen)

Alle Angaben ohne Gewähr. Was als „vermutlich“ oder „unbelegt“ markiert ist, wurde nicht durch IBM-Dokumentation bestätigt.

## Systemübersicht

IBM AS/400 Typ 9404, S/N 44-02710, ausgeliefert mit OS/400 V1R1M0 (1988). Das Modell (vermutlich B10 oder B20) ist noch offen: Es ergibt sich aus der Prozessorkarte.

| Merkmal | Wert |
| --- | --- |
| Maschinentyp | 9404 |
| Seriennummer | 44-02710 (Barcode Rahmen: 62940402710) |
| Software bei Auslieferung | OS/400 V1R1M0, 5728-SS1 (Label: R01M00, Release Level 1.0) |
| Lizenz-Aufkleber | italienisch („NOME“), vermutlich über IBM Italien geliefert |
| Bedienfeld | deutschsprachig, vollständig, Schlüssel für Modusschalter vorhanden |
| Leistung | 1,2 kVA, einphasig, 50/60 Hz |
| Spannung / Strom | 200–240 V / 6,0–5,0 A (alternativ 100–125 V / 12,0–9,6 A) |
| Kartenkäfig | 9 Steckplätze; bei 3 mittleren ist der untere Rückwandstecker nicht bestückt (dort scheint die grüne Platine durch) |
| Gehäusezustand | zerlegt, alle Teile vorhanden; Rost am Rahmen unter dem Notschalter; Oberseite: Etikett P/N 92X4001, L.T. 843644, N. 4004 (rot), handschriftlich „43-88“ (vermutlich Woche 43/1988), Barcode 44 02710; Wasserflecken und Laufspuren auf dem Blech; innen: Etikett PN 92X4044, EC 843634, VN 8646, 09/88 (Lieferant und Herstelldatum des Blechteils) |

Zusätzlich sind Teile einer zweiten AS/400 vorhanden, die vor vielen Jahren zerlegt wurde: Von ihr wurden nur die Einschübe, die Backplane und einzelne Karten behalten (z. B. Nr. 16). Alle Storage-Einschübe (Nr. 10–13 und 15: drei Platten, Bandlaufwerk, 8-Zoll-Laufwerk) stammen aus der vollständigen Maschine (S/N 44-02710). Bei doppelten Karten ist offen, welche zu welcher Maschine gehört. Unklar ist auch, ob beide Maschinen gemeinsam (aus derselben Firma) oder getrennt erworben wurden; die Platten der zweiten Maschine sind derzeit nicht auffindbar.

### Steckplatz-Symbole

Die Steckplätze sind auf der Leiste am Netzteil mit Symbolen markiert. Dasselbe Symbol steht auf dem Label der passenden Karte, so findet jede Karte ihren Platz.

| Steckplatz | Symbol | Bekannte Karte |
| --- | --- | --- |
| 1 | Sanduhr / Doppelkeil | – |
| 2 | Kreuz (+) | – |
| 3 | Kleeblatt | – |
| 4 | Kleeblatt | – |
| 5 | Kleeblatt | – |
| 6 | Kleeblatt oder Kreis | – |
| 7 | Kleeblatt oder Kreis | – |
| 8 | Quadrat (■) | Systemprozessor 21F4316 |

![Netzteil mit Steckplatz-Symbolen 1–8](fotos/00-system/01-netzteil-mit-steckplatz-symbolen-1-8.jpg)

### Lauffähige Belegung (Stand 14.12.2026)

Mit dieser Belegung lädt die Maschine den Licensed Internal Code bis A600 5004 (wartet auf die Konsole).

| Steckplatz | Symbol | Karte | Aufgabe |
| --- | --- | --- | --- |
| 1 | Sanduhr | Regler 92X3027 (Nr. 5) | erzeugt aus +24 V die Logikspannungen |
| 2 | + | MFIOP #2507 (Nr. 23) | Platten, Band, Diskette, Kommunikationsports |
| 3 | Kleeblatt | Twinax-Controller #6140 (Nr. 7) | Terminals und Konsole (Port 0, Adresse 0) |
| 4, 5 | Kleeblatt | leer | weitere IOPs |
| 6 oder 7 | Kleeblatt/Kreis | Hauptspeicher FN 4104 (Nr. 17) | Arbeitsspeicher |
| 8 | ■ | Prozessor FN 2508 (Nr. 4) | CPU der B-Serie |

Stromversorgung: Hauptnetzteil 92X3049 (Nr. 22) mit Zusatzmodul 92X3030 (Nr. 21). Platten: Ladequelle muss in Geräteposition 1 (unterste) stecken, die übrigen Platten werden über ihre Seriennummer zugeordnet. Bandlaufwerk Nr. 13 bleibt abgesteckt, weil es den IPL mit 2507 0001 abbricht.

Aus der zweiten Maschine (Modell E10, 1992), passt nicht in die B-Serie: Prozessor FN 2532 (Nr. 16), MFIOP #2615 (Nr. 6, führt zu 2615 B3E9), Backplane 22F0186 (Nr. 20).

Nummern auf den IBM-Etiketten: FN/FC (Feature Number/Code) sagt, was die Karte ist (z. B. 2507 = MFIOP) und ist meist die richtige Suchnummer; PN ist die Ersatzteilnummer; CA bezeichnet die Baugruppe; EC ist der Änderungsstand.

### Fotos System

Lizenz-Aufkleber mit Maschinentyp, Seriennummer und Release:

![Lizenz-Aufkleber 9404, S/N 44-02710, V1R1](fotos/00-system/02-lizenz-aufkleber-9404-s-n-44-02710-v1r1.jpg)

Typenschild mit Stromdaten:

![Typenschild 9404, 1,2 kVA](fotos/00-system/03-typenschild-9404-1-2-kva.jpg)

Gehäuse vorne, Laufwerksschachte leer, Bedienfeld vollständig:

![Gehäuse vorne mit Bedienfeld](fotos/00-system/04-gehaeuse-vorne-mit-bedienfeld.jpg)

Gehäuse hinten, Kartenkäfig mit 9 Steckplätzen:

![Gehäuse hinten mit Kartenkäfig](fotos/00-system/05-gehaeuse-hinten-mit-kartenkaefig.jpg)

Gehäuse-Oberseite mit Etikett 92X4001 und Datum „43-88“, Wasserflecken sichtbar:

![Gehäuse-Oberseite 92X4001](fotos/00-system/06-gehaeuse-oberseite-92x4001.jpg)

![Barcode Seriennummer 44 02710](fotos/00-system/07-barcode-seriennummer-44-02710.jpg)

Etikett innen im Gehäuse, PN 92X4044, 09/88:

![Etikett 92X4044 innen](fotos/00-system/08-etikett-92x4044-innen.jpg)

Kartenkäfig/Backplane von oben: links die Lüftungsgitter der Steckplätze, in der Mitte die Rückseite der Laufwerks-Backplane mit Flachbandkabel (Schlauch mit rotem Ring), Stromsteckern und einem 9-poligen D-Sub-Stecker neben einem IBM-Modul:

![Backplane von oben](fotos/00-system/09-backplane-von-oben.jpg)

Die Flachbandkabel der Laufwerksschächte enden direkt an der Backplane. Der Controller für die internen Laufwerke ist daher eine Karte im Kartenkäfig, die über die Backplane angebunden ist; diese Karte ist noch nicht identifiziert.

Nr. 19 – Backplane 92X6586 und Kartenkäfig:

![Backplane-Abdeckung 72X6407](fotos/19-backplane/01-backplane-abdeckung-72x6407.jpg)

![Kartenkäfig leer](fotos/19-backplane/02-kartenkaefig-leer.jpg)

![Backplane Kartenseite im Rahmen](fotos/19-backplane/03-backplane-kartenseite-im-rahmen.jpg)

![Backplane Kartenseite, PN 92X6586](fotos/19-backplane/04-backplane-kartenseite-pn-92x6586.jpg)

![Backplane Rückseite mit Strom- und Laufwerkssteckern](fotos/19-backplane/05-backplane-rueckseite-mit-strom-und-laufwerkssteckern.jpg)

Nr. 20 – Backplane 22F0186 der zweiten Maschine (1992):

![Backplane 2 Rückseite](fotos/20-backplane-zweite-maschine/01-backplane-2-rueckseite.jpg)

![Aufdruck AFD 22F0185 EC 844998, 92-16](fotos/20-backplane-zweite-maschine/02-aufdruck-afd-22f0185-ec-844998-92-16.jpg)

![Label 05928](fotos/20-backplane-zweite-maschine/03-label-05928.jpg)

![Backplane 2 Kartenseite](fotos/20-backplane-zweite-maschine/04-backplane-2-kartenseite.jpg)

![PN 22F0186 EC 844998, handschriftlich 226](fotos/20-backplane-zweite-maschine/05-pn-22f0186-ec-844998-handschriftlich-226.jpg)

## Inventar

Spalte „Maschine“: „Eigene“ ist die vollständige B-Maschine (S/N 44-02710, 1988), „Zweite“ die zerlegte Maschine (Backplane von 1992). „gesichert“ heißt vom Besitzer bestätigt, „vermutl.“ aus Baujahr oder Bauart abgeleitet.

| Nr. | Teil | Maschine | PN | FN | CA | Label | Revision / Datum | Steckplatz | Status | Bemerkung |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Six-Line Communications Controller (#2623), Kommunikations-IOP | Zweite (vermutl.) | 85F7223 | 2623 | 87G2232 | 3H | MC68EC020, Bauteile 1996/97 | offen | Ungeprüft | Träger für Leitungsadapter; S/N 537982032 |
| 2 | Leitungsadapter für #2623 (seriell, vermutlich EIA-232/V.24), neuere Revision | offen | 21F9941 | 6152 | 8193651 | 3H | QFP-ASIC 61F3566, Flash M28F256 | offen | Ungeprüft | DC534184187; BABT-Zulassung (UK) |
| 3 | Leitungsadapter für #2623, ältere Revision | offen | 21F9941 | 6152 | 21F9952 | 3D | Keramikmodul 21F2494, EPROM 21F9943 E/C 844654, ca. 1991/92 | offen | Ungeprüft | DC532729004; EPROM-Aufkleber nicht nass machen |
| 4 | Systemprozessor-Karte (IMPI), sehr wahrscheinlich | Eigene (vermutl.) | 21F4316 | 2508 | 21F2698 | – | Datumscodes 1988 | 8 (Symbol ■) | Ungeprüft | DC538978014; Original-Baujahr der Maschine |
| 5 | Spannungsregler-/DC-DC-Karte (Stromversorgung im Kartenkäfig), vermutlich | Eigene (gesichert) | 92X3027 | – | – | – | Platine EC 843630, Aufdruck 9108 | 1 (Symbol Sanduhr) | Sichtprüfung OK | Elkos (Nichicon) optisch einwandfrei, ESR-Messung offen; kein Kurzschluss zwischen Schienen und GND; Eingang vermutlich +24 V (unbestätigt); Label ohne weitere Angaben; +24-V-Kennzeichnung auf der Platine |
| 6 | Multifunktions-IOP (MFIOP) #2615, Nachfolger des #2507; steuert u. a. Platten über die Backplane, 3 Plätze für Leitungsadapter (2 belegt mit je einem 21F9941 alt und neu, 1 leer) | Zweite (gesichert, E10) | 59X4819 | 2615 | 85F7172 | 3D | Datumscodes 1992 | 2 (Symbol +) | Ungeprüft | DC532825028; 2 EPROMs (85F7168 u. a.) mit Aufkleber; Uhrenquarz 32,768 kHz |
| 7 | Twinax-Workstation-Controller #6140 (Konsole, Terminals, Drucker) | Eigene (vermutl.) | 21F1888 | 6140 | 74F2253 | 3H | Datumscodes 1991/92 | 3, 4 oder 5 (Symbol Kleeblatt) | Ungeprüft | DC532825041; EPROM 74F2255 E/C 894822; Frontblech P/N 21F9649 EC896491; braucht 8-Port-Twinax-Anschlusskabel |
| 8 | 8-Port-Twinax-Anschlusskabel (Box mit Ports 0–7, D-Sub-25-Stecker) für #6140 | Eigene (vermutl.) | 21F5093 | – | – | – | EC 895709 | extern, am #6140 | Ungeprüft | Etikett außerdem „(9842)“ und „4700“; Kontakte vor Benutzung prüfen |
| 9 | 4-Port-Twinax-Anschlussbox (Ports 0–3, D-Sub-9-Stecker), Zuordnung offen | Zweite (vermutl.) | – | – | – | – | – | extern | Ungeprüft | gehört zu einem zweiten Workstation-Controller mit 9-poligem D-Sub-Anschluss (noch nicht gereinigt/fotografiert), ziemlich sicher aus der neueren Maschine |
| 10 | Festplatten-Einschub (Kassette mit eigenem Netzteil, Lüfter, 3,5-Zoll-Platte und Controller), meldet sich als „IBM 0661371“ Rev. „B i“, SCSI-2, 625.356 Blöcke à 520 Byte = 325.185.120 Byte (ca. 320 MB) | Eigene (gesichert, Nachrüstung 12/91) | 73F9248 | 6105 (FC) | – | – | EC 0896461; Bauteile 1990/91 | Laufwerksschacht | Geprüft OK | SN 447006354; Platte PN 93X0911 SN 57 0108970 CES (Etikett 022891), Elektronik 73F9036 EC 894725 (5/91); Netzteil ROAL Model 028 (07.91), gereinigt; Kabeletikett „Forn. Data 12/91“ (Liefer-/Einbaudatum); Controller mit WD33C93A, WD10C00A, WD60C40; Abbild 0661371\_02229.img mit sg\_dd am 02.12.2026, fehlerfrei (625356 Blöcke, Größe exakt, SHA-256 erstellt); 1 von 3 Platten |
| 11 | Festplatten-Einschub mit IBM-Platte Typ 0671 (5,25 Zoll, Originalgeneration), SCSI, meldet sich als „IBM 0671S15“ Rev. 200, 616.392 Blöcke à 520 Byte = 320.523.840 Byte (ca. 320 MB) | Eigene (gesichert) | 72X6363 | 6100 (FC) | – | – | Platte 1988 (Rochester, MN) | Laufwerksschacht | Geprüft OK | Etikett 102188-842784-42164-E15, Barcode 04649420 1; eigenes Netzteil mit Kühlkörper, 24-V-Lüfter Canon (Datum 881754?); Einschub SN 442009013, EC 0843677; Seitenlabel Platte PN 92X3080, SN 32663, EC 842771 / 843639A, 10C0043278; Platinen-Elektronik 6494171B (1988): Intel/Signetics 87C51, DSP TI TMS320C10, ADSI-Controller (ADS10C00, ADS-3570A, 2× ADS-5050A), IBM 6494110/6494112; DIP-Schalter 1–7 Stellung nicht verändern; Abbild 0671\_32663.img mit sg\_dd erstellt am 02.12.2026, fehlerfrei; 2 von 3 Platten |
| 12 | Festplatten-Einschub mit IBM-Platte Typ 0671, baugleich mit Nr. 11 | Eigene (gesichert) | 72X6363 | 6100 (FC) | – | – | 1988 | Laufwerksschacht | Geprüft OK | Einschub SN 442009035, EC 0843677; Seitenlabel Platte PN 92X3080, SN 33901, 10C0043637; Platine 6494171B wie Nr. 11 (IBM 6494110 mit anderem Losdatum); läuft am Linux-PC (AHA-2940U2W), Abbild 0671\_33901.img (ursprünglich disc1.img) mit sg\_dd erstellt am 01.12.2026, fehlerfrei, Größe exakt, enthält Daten (u. a. deutsche Texte); 3 von 3 Platten |
| 13 | 1/4-Zoll-Bandlaufwerk (QIC), Tandberg TDC 3600 für IBM, SCSI, im Einschub | Eigene (gesichert) | 92X4179 (Einschub), 92X4180 (Laufwerk) | 6346 (FC) | – | – | Garantie-Feld: Oktober 1988 | Laufwerksschacht | Defekt (vermutl.) | Einschub SN 445004002, EC 0843876; Laufwerk SN 3634318, EC 826987; zweites Teil PN 92X3160 SN 13571; Andruckrolle (Capstan) vor Benutzung prüfen |
| 14 | Bandkassette Sony QD6525 (QIC, 525 MB, 1020 ft) | offen | – | – | – | – | jünger als das Laufwerk | – | Ungeprüft | 525-MB-Format passt vermutlich nicht zum TDC 3600 (Nr. 13); nicht beschreiben, könnte Daten einer späteren Sicherung enthalten |
| 15 | 8-Zoll-Diskettenlaufwerk im Einschub, mit eigenem Netzteil (AROS) | Eigene (gesichert) | 92X4041 (Einschub), 2452503 (Laufwerk) | 6132 (FC) | – | – | Netzteil Woche 40/1988 | Laufwerksschacht | Ungeprüft | Einschub SN 444003175, EC 0843617; Laufwerk SN 0011081005 0, EC 826952; Netzteil PN 92X3090, EC 843639A, AROS 25323 / Platine 10161, MFG 44-WK; Schrittmotor Japan Servo KP4M4-019; nur oberflächlich gereinigt; Gründliche Reinigung offen: Führungsstangen, Kopf und Andruckfilz; Elkos prüfen |
| 16 | Prozessorkarte des Modells E10 (FC 2532 laut midrange-l, passt nicht in den Systembus älterer Modelle); bisherige Beschreibung: Karte mit eigenem Prozessor, Pufferspeicher und 2 externen 50-poligen Steckern; kein interner Laufwerkscontroller (interne Laufwerke hängen über die Backplane); externe Stecker vermutlich für externe Geräte, Funktion unbestätigt | Zweite (gesichert) | 73F9390 | 2532 | 73F9391 | 3H | Datumscodes 1992 | stammt aus der zweiten (zerlegten) AS/400; Label-Symbol ■ mit Pfeil | Ungeprüft | DC532816086; EPROM 73F9395 S/N 2816086 (c) IBM 1992; Module 22F0202 (handschr. „G7“), 22F0194 (roter Punkt), 73F9144, 3× 05F5669, 2× 87X0079; 20× IBM 37F5478; 12× National 8963; Takt 22,1184 und 4,000 MHz |
| 17 | Hauptspeicherkarte, 40 × OKI M514256 (1 Mbit DRAM), vermutlich 4 MB plus ECC | Eigene (vermutl.) | 72X6396 | 4104 | 21F2640 | – | Datumscodes 1988 | 6 oder 7 (Symbol Kreis ●) | Ungeprüft | DC108931151; einzige Speicherkarte, die der zerlegten Maschine fehlt; wegen Baujahr 1988 vermutlich Original dieser Maschine; Kapazität aus Chip-Anzahl geschätzt; weitere Kassetten für Speichererweiterung sind leer |
| 18 | Bedienfeld-Elektronik (Front Panel) mit Schlüsselschalter und Notschalter | Eigene (gesichert) | 72X6426 (Platine) | – | – | – | 1988 | im Gehäuse (Front) | Defekt | Intel N80C31BH + N82C55A-2, EPROM 27C64A P/N 72X6425 EC 843635; starke türkise Kupferkorrosion am Halteblech und an den Kontakten des Notschalters (roter Kippschalter) – Ursache vermutlich ausgelaufener Puffer-Akku (NiCd/NiMH-Stab, entfernt, Kabelenden korrodiert); Akku ersetzen, Schalter vermutlich tauschen; Platine selbst sauber |
| 19 | Backplane des Kartenkäfigs (8 Steckplätze) mit Kunststoffrahmen und Abdeckung | Eigene (gesichert) | 92X6586 (Platine), 72X6407 / 72X6511 (Abdeckung) | – | – | – | Platine EC 840777, Datum 40/88 | Kartenkäfig | Ungeprüft | Abdeckung EC 843604, „2384 FW 42“; Rückseite: 9-poliger Stromstecker (braun) und 3 Flachbandstecker zu den Laufwerken; 3 Steckplätze nur mit oberem Stecker (IOP-Plätze); handschriftliche „1“/„7“ auf der Rückseite; gehört zur vollständigen Maschine (S/N 44-02710); die Backplane der zweiten Maschine ist separat vorhanden |
| 20 | Backplane der zweiten (zerlegten) Maschine, neuere Generation | Zweite (gesichert) | 22F0186 (Leerplatine 22F0185) | – | – | – | EC 844998, Datum 92-16 (1992) | Reserve | Ungeprüft | Hersteller ZINCO, Label 05928, handschriftlich „226“; andere Steckplatzbelegung als Nr. 19 (5 Plätze mit zwei Steckern, 2 mit einem, 1 versetzter Regler-Platz); nicht 1:1 gegen die 1988er-Backplane tauschbar |
| 21 | Zusatz-Netzteilmodul +24 V / 11 A (Leistungserweiterung für Hauptnetzteil Nr. 22), Procond Elettronica, Longarone (Italien) | Eigene (gesichert, Nachrüstung 1991) | 92X3030 | – | – | – | EC 843935A; Typenschild W. 05/91; Trafos 07-91 / 08-91 | steckt mit J3 in der Erweiterungsbuchse von Nr. 22 | Ungeprüft | Procond COD. 428.45.1020, SN 012579; Eingang 100–127 V\~ 5,9 A / 200–240 V\~ 3,2 A, 50/60 Hz; TÜV Bayern, UL, CSA; 4 große Sprague-Siebelkos (Zwischenkreis), Folienkondensator ERO MKP1841 2,2 µF 400 V, X2-Entstörkondensator ERO F1772, Übertrager ZEM 41107 0539 und 41107 8003 (Hi-Pot getestet), LM339N; Staub/Ablagerungen um die Mitte der Platine; Gehäuse war genietet (Nieten aufgebohrt); Siebelkos und die 3 Ausgangselkos vor Inbetriebnahme prüfen; laut Besitzer aus der vollständigen Maschine, Datum 05/91, also 1991 nachgerüstet (passt zur Platte Nr. 10 von 12/91); laut Typenschild von Nr. 22 steigt der 24-V-Strom mit diesem Modul von 13 A auf 22 A (Feature #5133 laut blog.404.at); J3 ist die Steckverbindung zum Hauptnetzteil, keine eigene Belegung nötig |
| 22 | Hauptnetzteil (Basisnetzteil) +24 V / +12 V / +5 V, Procond Elettronica, mit Steckplatz-Symbolleiste 1–8 an der Front | Eigene (gesichert) | 92X3049 | – | – | – | EC 843898; W. 42/88 (Original) | Netzteilschacht unter dem Kartenkäfig | Geprüft OK (läuft stabil, 24,5 V) | Procond COD. 428.45.1021, SN 004217, REA 5317446; Eingang 200–240 V\~ 4 A (mit Nr. 21: 7 A), 100–127 V\~ 7 A (12 A); Ausgang ohne Nr. 21: +24 V 13 A, +12 V 50 mA, +5 V 300 mA; mit Nr. 21: +24 V 22 A, +12 V 0 mA, +5 V 300 mA; Erweiterungsbuchse für Nr. 21, Burndy-Stecker 107-203-4BM1, 2 große Ausgangsstecker zur Backplane, D-Sub mit Kabel (Steuerung); 4 Siebelkos, Elko 820 µF 160 V, Relais, 2× X2 ERO F1772, LM339N, SN74LS-Logik, CD4040; war stark verstaubt, Grobreinigung erfolgt; Feinreinigung und Elko-Prüfung offen; am 14.12.2026 über Glühbirnen-Vorschaltung und danach direkt am Netz erfolgreich eingeschaltet, +24 V im Leerlauf 24,5 V (an den Laufwerksanschlüssen gemessen) |
| 23 | Multifunktions-IOP (MFIOP) #2507, Original-MFIOP der B-Serie | Eigene (gesichert) | offen | 2507 | offen | – | offen | 2 (Symbol +) | Funktioniert | am 14.12.2026 statt #2615 eingebaut, danach läuft der IPL weiter und greift auf Platten und Bandlaufwerk zu; Fotos und Label-Daten folgen |
| 24 | Zweites 1/4-Zoll-Bandlaufwerk im Einschub, außen gleich wie Nr. 13, aber blauer statt grauer Knopf | Zweite (vermutl.) | offen | offen | – | – | offen | Laufwerksschacht | Ungeprüft | am 14.12.2026 gefunden; Labels und Laufwerkstyp noch offen; falls TDC 4100/4120/4220-Klasse, könnte es die QD6525-Bänder (Nr. 14) lesen |

Alle drei Platten der Maschine sind seit 02.12.2026 als Rohabbild (520-Byte-Sektoren, sg\_dd) mit SHA-256-Prüfsumme gesichert: 0671\_33901.img und 0671\_32663.img (je 320.523.840 Byte), 0661371\_02229.img (325.185.120 Byte). Die Abbilder enthalten vermutlich Geschäftsdaten des früheren Betreibers und werden vertraulich behandelt.

## Einzelteile im Detail

### 1 – Six-Line Communications Controller #2623

Kommunikations-IOP mit eigenem Prozessor in einer Metallkassette. Er steuert die seriellen WAN-Leitungen und nimmt bis zu drei Leitungsadapter auf. Laut IBM unterstützt er bis zu drei V.35-SDLC-Leitungen für T1/E1/J1, insgesamt bis zu sechs Leitungen je nach Adapter. Die Basis-Variante heißt #9623. Für Twinax-Konsole oder LAN wird er nicht benötigt. Er hat dieselben drei Adapterplätze wie die Karte FN2615 (Nr. 6), ist aber rund fünf Jahre jünger (1996/97 statt 1992) und deutlich höher integriert; für das alte OS/400 ist eher die FN2615 die passende Wahl.

Die Platine im Inneren ist ein eigenständiger Rechner mit 68020-Prozessor, Firmware-EPROMs und 3 MB DRAM. Laut Datumscodes stammen die Bauteile aus 1996/97, also deutlich später als die Maschine (1988).

| Bauteil | Kennzeichnung | Funktion |
| --- | --- | --- |
| Prozessor | Motorola MC68EC020FG16 (Datum 9607) | 68020-CPU, 16 MHz |
| Firmware | 2 × EPROM, P/N 59X4872 und 59X4873 | IOP-Code, Aufkleber decken UV-Fenster ab |
| ASICs | IBM 02G2791, 02G2794, 02G2797 (je 5352) | Kommunikations- und Bus-Logik |
| Weiterer IBM-Baustein | 02G2750 | vermutlich Bus-Steuerung |
| Speicher | 6 × Hitachi HM514260 (Datum 9652) | 256K × 16 DRAM, zusammen 3 MB |
| Adapter-Stecker | Burndy RP196U3ORD | Anschluss der Leitungsadapter |
| Label | 3H2G4982032, CA 87G2232 | Seriennummer und Card Assembly |

Offen ist, ob dieser #2623 mit V1R1 und einer 9404 der B-Serie läuft. Wegen des Baujahrs ist eher ein neueres OS/400 nötig. Die dunklen Ränder um die Tantal-Kondensatoren auf dem Foto waren Staub und sind nach dem Reinigen weg. Vor dem ersten Einschalten die Versorgungsschienen auf Kurzschluss messen.

### 2 und 3 – Leitungsadapter 21F9941 / FN6152

Zwei Revisionen derselben Karte: gleiche Teilenummer und gleiches Feature, daher funktional gleichwertig. Sie steckt im #2623 und stellt eine serielle Leitung über einen 25-poligen D-Sub-Stecker bereit. Dass FN6152 die EIA-232/V.24-Variante ist, ist eine Vermutung (die 6153 ist der V.35-Adapter).

| Merkmal | Nr. 3 (älter) | Nr. 2 (neuer) |
| --- | --- | --- |
| Card Assembly | 21F9952 | 8193651 |
| Hauptchip | IBM-Keramikmodul 21F2494 | QFP-ASIC 61F3566 |
| Firmware | EPROM 21F9943, E/C 844654 | Flash ST M28F256 (32 KB) |
| Datumscodes | ca. 1991/92 | etwas später |

Beim Waschen von Nr. 3 den EPROM-Aufkleber abkleben: Er deckt das UV-Löschfenster ab.

### 4 – Systemprozessor-Karte 21F4316 / FN2508

Große Karte mit Metall-Trägerplatte und zwei Burndy-Steckern zur Rückwand. Alle Datumscodes stammen aus 1988, sie passt also zur Originalausstattung. Bauart und Siegel-Hinweis sprechen klar für den IMPI-Systemprozessor; eine Quelle für FN2508 fehlt noch. Ob B10 oder B20, ist damit noch offen.

| Bauteil | Kennzeichnung | Anmerkung |
| --- | --- | --- |
| Hauptmodul (blauer Deckel) | IBM 93X0128, „1 … 0210 IBM 51 … 840“ | größter Baustein, vermutlich Prozessorkern |
| Logik-Modul | IBM 92X4450 / IBM5352, 7S | Datum 1883… = 1988 |
| Logik-Modul | IBM 92X6512ESD, IBM 14 PQ | Datum 1882… |
| Logik-Modul | IBM 92X6516 / IBM5352, 7S | Datum 1883… |
| Logik-Modul | IBM 92X4351 / IBM5352 | Datum 1883… |
| Modul | IBM 58X4377ESD, IBM 14 (3 Stück) | Datum 1883… |
| Modul | IBM 64?0063ESD, IBM 9314 | erste Ziffern unsicher |
| Firmware-PROM | P/N 21F4318, S/N 8978014 (blauer Punkt) | Aufkleber nicht entfernen |
| Speicher | IBM 83X4127 („14 14 PQ, 883“), mehrere | IBM-Speicherbausteine, 1988 |
| Speicher | TI 68X6004 (8826) | 1988 |
| Takt | 4,1943 MHz (8804) und 4,0000 MHz (8747) | Quarzoszillatoren |
| Leerplatine | 21F2699 (Silkscreen) | handschriftlich „21F2698 8803“ |
| Stecker | 2 × Burndy RPIG150U3ORB (Datum 8832) |  |

### 5 – Spannungsregler-Karte 92X3027

Schaltnetzteil-Karte für Steckplatz 1 (Symbol Sanduhr) mit zwei Übertragern, Leistungstransistoren am Kühlkörper, mehreren großen Elkos und Komparatoren (LM339, LM324) zur Überwachung. Die Platine trägt eine +24-V-Kennzeichnung und den Aufdruck 9108, vermutlich 1991. Die Elkos sind nach so langer Lagerung der kritischste Punkt: vor dem ersten Einschalten auf Ausbeulung und Leckage prüfen, idealerweise ESR messen.

### 6 – Karte 59X4819 / FN2615

Große Steuerkarte für Steckplatz 2 (Symbol +) mit drei Kabelsteckern an der Frontkante. Alle Datumscodes stammen aus 1992, sie wurde also nachgerüstet oder getauscht. In den drei Frontplätzen stecken Leitungsadapter 21F9941 (zwei belegt, einer leer): Die Karte ist also ein Kommunikations-IOP wie der #2623. Dazu passt der Schnittstellentakt 19,6608 MHz; das „+“ auf dem Label des älteren Adapters verweist ebenfalls auf diesen Steckplatz 2. Eine Quelle für FN2615 fehlt noch.

| Bauteil | Kennzeichnung |
| --- | --- |
| Prozessor | Motorola PGA mit Goldkappe, IBM-Nr. 23F0221 (SC81160R2-0, 1992) |
| Logik-Module | IBM 21F6213, 21F4758, 21F6540, 21F6304, 21F6188 (u. a., 1992) |
| Kleine Module | IBM 4492341 (4 Stück) |
| Firmware | 2 × EPROM 68X6050 mit IBM-Aufkleber (P/N 85F7168 und 85F716x, E/C B4016) |
| Speicher | Hitachi 68X6134 (4 Stück), Hitachi 641 3083 (2 Stück) |
| Takt | 20,000 MHz, 19,6608 MHz, 32,768 kHz |
| Stecker | 2 × Burndy zur Rückwand, 3 × Kabelstecker vorne (SD 9206) |

### 7 – Twinax-Workstation-Controller #6140 (21F1888)

Diese Karte steuert die Twinax-Terminals und damit die Konsole. Laut IBM bietet der #6140 einen 8-Port-Anschluss für bis zu 40 Twinax-Geräte ([Quelle](https://office.manualsonline.com/manuals/mfg/ibm/as400e.html?p=172)). Am Frontstecker hängt dazu ein 8-Port-Anschlusskabel (Kabelpeitsche), an dessen Ports die Terminals kommen. Die Datumscodes stammen aus 1991/92.

| Bauteil | Kennzeichnung |
| --- | --- |
| Prozessor/ASIC | 2 × Motorola SC38RG012CI01 bzw. …CI04 (IBM 21F9984, 1992) |
| Weiterer Baustein | Intel 23F0345 (© Intel ’82, PLCC, 1991) |
| Logik-Modul | IBM 64?0644 / IBM53, handschriftlich „C3“ |
| Firmware | EPROM P/N 74F2255, E/C 894822 |
| Takt | 32,000 MHz (NDK, 1992) |
| Leitungstreiber | Widerstands-/Diodenreihen und zwei Metallbauteile vor dem Frontstecker |
| Frontblech | P/N 21F9649, EC896491 |

### Fotos Karten

Nr. 1 – Label des #2623:

![Label #2623, PN 85F7223](fotos/01-2623-comm-controller/01-label-2623-pn-85f7223.jpg)

Nr. 1 – Platine des #2623 ausgebaut:

![Platine #2623 mit MC68EC020 und IBM-ASICs](fotos/01-2623-comm-controller/02-platine-2623-mit-mc68ec020-und-ibm-asics.jpg)

Nr. 2 – Leitungsadapter, neuere Revision (CA 8193651):

![Adapter 21F9941 neuere Revision](fotos/02-leitungsadapter-neu/01-adapter-21f9941-neuere-revision.jpg)

Nr. 3 – Leitungsadapter, ältere Revision (CA 21F9952):

![Adapter 21F9941 ältere Revision](fotos/03-leitungsadapter-alt/01-adapter-21f9941-aeltere-revision.jpg)

Nr. 4 – Systemprozessor-Karte 21F4316 / FN2508:

![Prozessorkarte 21F4316, FN2508](fotos/04-prozessor-fn2508/01-prozessorkarte-21f4316-fn2508.jpg)

Nr. 4 – Detailaufnahmen der Prozessorkarte (Hauptmodul, Logik-Module, Firmware-PROM, Speicher):

![Hauptmodul 93X0128 und Modul 9314](fotos/04-prozessor-fn2508/02-hauptmodul-93x0128-und-modul-9314.jpg)

![Logik-Modul 92X4450](fotos/04-prozessor-fn2508/03-logik-modul-92x4450.jpg)

![Logik-Modul 92X6512](fotos/04-prozessor-fn2508/04-logik-modul-92x6512.jpg)

![Logik-Modul 92X6516 und PROM 21F4318](fotos/04-prozessor-fn2508/05-logik-modul-92x6516-und-prom-21f4318.jpg)

![Module 58X4377 und 92X4351](fotos/04-prozessor-fn2508/06-module-58x4377-und-92x4351.jpg)

![PROM 21F4318 und Oszillator 4 MHz](fotos/04-prozessor-fn2508/07-prom-21f4318-und-oszillator-4-mhz.jpg)

![Speicher IBM 83X4127 und TI 68X6004, Platine 21F2699](fotos/04-prozessor-fn2508/08-speicher-ibm-83x4127-und-ti-68x6004-platine-21f2699.jpg)

Nr. 5 – Spannungsregler-Karte 92X3027:

![Spannungsregler-Karte 92X3027](fotos/05-regler-92X3027/01-spannungsregler-karte-92x3027.jpg)

Nr. 6 – Karte 59X4819 / FN2615:

![Label 59X4819, FN2615](fotos/06-mfiop-2615/01-label-59x4819-fn2615.jpg)

![Karte 59X4819 gesamt](fotos/06-mfiop-2615/02-karte-59x4819-gesamt.jpg)

![Logik-Module 21F6213, 21F4758](fotos/06-mfiop-2615/03-logik-module-21f6213-21f4758.jpg)

![Motorola-Prozessor 23F0221 und EPROMs](fotos/06-mfiop-2615/04-motorola-prozessor-23f0221-und-eproms.jpg)

![Module 21F6540, 21F6188 und 20-MHz-Oszillator](fotos/06-mfiop-2615/05-module-21f6540-21f6188-und-20-mhz-oszillator.jpg)

![Modul 21F6304 und Speicher](fotos/06-mfiop-2615/06-modul-21f6304-und-speicher.jpg)

Nr. 7 – Twinax-Workstation-Controller #6140 (21F1888):

![Karte 21F1888 gesamt mit Label FN6140](fotos/07-twinax-6140/01-karte-21f1888-gesamt-mit-label-fn6140.jpg)

![Modul IBM53 mit Markierung C3 und Leitungstreiber](fotos/07-twinax-6140/02-modul-ibm53-mit-markierung-c3-und-leitungstreiber.jpg)

![Motorola SC38RG012CI01 / IBM 21F9984](fotos/07-twinax-6140/03-motorola-sc38rg012ci01-ibm-21f9984.jpg)

![EPROM 74F2255](fotos/07-twinax-6140/04-eprom-74f2255.jpg)

![Intel 23F0345 und 32-MHz-Oszillator](fotos/07-twinax-6140/05-intel-23f0345-und-32-mhz-oszillator.jpg)

![Frontblech P/N 21F9649 EC896491](fotos/07-twinax-6140/06-frontblech-p-n-21f9649-ec896491.jpg)

Nr. 8 – 8-Port-Twinax-Anschlusskabel 21F5093:

![8-Port-Twinax-Box mit D-Sub-25](fotos/08-twinax-8port-kabel/01-8-port-twinax-box-mit-d-sub-25.jpg)

Nr. 9 – 4-Port-Twinax-Anschlussbox mit D-Sub-9:

![4-Port-Twinax-Box mit D-Sub-9](fotos/09-twinax-4port-box/01-4-port-twinax-box-mit-d-sub-9.jpg)

Nr. 10 – Festplatten-Einschub 73F9248 / FC6105:

![Einschub geöffnet mit Label FC6105](fotos/10-platte-fc6105-0661/01-einschub-geoeffnet-mit-label-fc6105.jpg)

![Seitenlabel Platte 93X0911 und 73F9244](fotos/10-platte-fc6105-0661/02-seitenlabel-platte-93x0911-und-73f9244.jpg)

![Netzteil ROAL Model 028, verstaubt](fotos/10-platte-fc6105-0661/03-netzteil-roal-model-028-verstaubt.jpg)

![Platte 93X0911 mit Elektronik](fotos/10-platte-fc6105-0661/04-platte-93x0911-mit-elektronik.jpg)

![Unterseite der Platte](fotos/10-platte-fc6105-0661/05-unterseite-der-platte.jpg)

![Controller mit WD33C93A](fotos/10-platte-fc6105-0661/06-controller-mit-wd33c93a.jpg)

![Frame/Electronics 73F9036](fotos/10-platte-fc6105-0661/07-frame-electronics-73f9036.jpg)

Nr. 10 nach der Reinigung:

![Festplatten-Einschub gereinigt](fotos/10-platte-fc6105-0661/08-festplatten-einschub-gereinigt.jpg)

Nr. 11 – Festplatten-Einschub mit IBM-Platte Typ 0671:

![Platte Typ 0671 im Einschub](fotos/11-platte-fc6100-0671-32663/01-platte-typ-0671-im-einschub.jpg)

![Einschub-Label PN 72X6363, FC6100](fotos/11-platte-fc6100-0671-32663/02-einschub-label-pn-72x6363-fc6100.jpg)

![Seitenlabel Platte PN 92X3080](fotos/11-platte-fc6100-0671-32663/03-seitenlabel-platte-pn-92x3080.jpg)

Nr. 11 – Elektronik-Platine der Platte Typ 0671:

![Platine 0671 gesamt](fotos/11-platte-fc6100-0671-32663/04-platine-0671-gesamt.jpg)

![ADSI-Controller und DSP TMS320C10](fotos/11-platte-fc6100-0671-32663/05-adsi-controller-und-dsp-tms320c10.jpg)

![Mikrocontroller N87C51 und IBM 6494112](fotos/11-platte-fc6100-0671-32663/06-mikrocontroller-n87c51-und-ibm-6494112.jpg)

![Signetics 87C51 und IBM-Module](fotos/11-platte-fc6100-0671-32663/07-signetics-87c51-und-ibm-module.jpg)

![DIP-Schalter 1–7](fotos/11-platte-fc6100-0671-32663/08-dip-schalter-1-7.jpg)

Nr. 12 – Festplatten-Einschub Typ 0671, baugleich mit Nr. 11:

![Platine der dritten Platte](fotos/12-platte-fc6100-0671-33901/01-platine-der-dritten-platte.jpg)

![Platte Typ 0671 (Nr. 12)](fotos/12-platte-fc6100-0671-33901/02-platte-typ-0671-nr-12.jpg)

![Seitenlabel PN 92X3080, SN 33901](fotos/12-platte-fc6100-0671-33901/03-seitenlabel-pn-92x3080-sn-33901.jpg)

![Einschub-Label FC6100, SN 442009035](fotos/12-platte-fc6100-0671-33901/04-einschub-label-fc6100-sn-442009035.jpg)

Nr. 13 – Bandlaufwerk Tandberg TDC 3600 (FC6346):

![Tandberg TDC 3600 Rückseite](fotos/13-band-tdc3600/01-tandberg-tdc-3600-rueckseite.jpg)

![Seitenlabel PN 92X4180](fotos/13-band-tdc3600/02-seitenlabel-pn-92x4180.jpg)

![Einschub-Label FC6346](fotos/13-band-tdc3600/03-einschub-label-fc6346.jpg)

Nr. 14 – Bandkassette Sony QD6525:

![Sony QD6525 525 MB](fotos/14-band-qd6525/01-sony-qd6525-525-mb.jpg)

Nr. 15 – 8-Zoll-Diskettenlaufwerk (FC6132):

![Labels Einschub FC6132 und Laufwerk](fotos/15-diskette-8zoll/01-labels-einschub-fc6132-und-laufwerk.jpg)

![Mechanik des 8-Zoll-Laufwerks](fotos/15-diskette-8zoll/02-mechanik-des-8-zoll-laufwerks.jpg)

![Netzteil-Label 92X3090, 40/88](fotos/15-diskette-8zoll/03-netzteil-label-92x3090-40-88.jpg)

![AROS-Netzteilplatine](fotos/15-diskette-8zoll/04-aros-netzteilplatine.jpg)

Nr. 16 – Karte 73F9390 / FN2532:

![Karte FN2532 gesamt](fotos/16-prozessor-e10-fn2532/01-karte-fn2532-gesamt.jpg)

![Label FN2532](fotos/16-prozessor-e10-fn2532/02-label-fn2532.jpg)

![Platine ohne Träger](fotos/16-prozessor-e10-fn2532/03-platine-ohne-traeger.jpg)

![Modul 22F0194 und EPROM 73F9395](fotos/16-prozessor-e10-fn2532/04-modul-22f0194-und-eprom-73f9395.jpg)

![Modul 73F9144](fotos/16-prozessor-e10-fn2532/05-modul-73f9144.jpg)

![Module 05F5669 und 87X0079](fotos/16-prozessor-e10-fn2532/06-module-05f5669-und-87x0079.jpg)

![Modul 22F0202 mit G7](fotos/16-prozessor-e10-fn2532/07-modul-22f0202-mit-g7.jpg)

![Speicherbausteine 37F5478](fotos/16-prozessor-e10-fn2532/08-speicherbausteine-37f5478.jpg)

![Treiber National 8963](fotos/16-prozessor-e10-fn2532/09-treiber-national-8963.jpg)

Nr. 17 – Hauptspeicherkarte 72X6396 / FN4104:

![Speicherkarte FN4104 gesamt](fotos/17-speicher-fn4104/01-speicherkarte-fn4104-gesamt.jpg)

![DRAM OKI M514256 und TI 68X6004](fotos/17-speicher-fn4104/02-dram-oki-m514256-und-ti-68x6004.jpg)

![Untere Hälfte der Speicherkarte](fotos/17-speicher-fn4104/03-untere-haelfte-der-speicherkarte.jpg)

Leere Kassetten (ohne Platine):

![Leere Kartenkassetten](fotos/17-speicher-fn4104/04-leere-kartenkassetten.jpg)

Nr. 18 – Bedienfeld-Elektronik 72X6426:

![Bedienfeld-Platine gesamt](fotos/18-bedienfeld/01-bedienfeld-platine-gesamt.jpg)

![Notschalter mit Kupferkorrosion](fotos/18-bedienfeld/02-notschalter-mit-kupferkorrosion.jpg)

![80C31, 82C55 und EPROM 72X6425](fotos/18-bedienfeld/03-80c31-82c55-und-eprom-72x6425.jpg)

![Ausgebauter Puffer-Akku mit korrodierten Kabelenden](fotos/18-bedienfeld/04-ausgebauter-puffer-akku-mit-korrodierten-kabelenden.jpg)

Nr. 21 – Hauptnetzteil 92X3030 (+24 V / 11 A, Procond Elettronica, 05/91), geöffnet

![Netzteil 92X3030 geöffnet, Siebelkos Sprague, MKP 2,2 µF, Übertrager ZEM](fotos/21-netzteil-92X3030/01-netzteil-92x3030-geoeffnet-siebelkos-sprague-mkp-2-2-uf-uebe.jpg)

![Typenschild Procond 92X3030, EC 843935A, SN 012579, W. 05/91](fotos/21-netzteil-92X3030/02-typenschild-procond-92x3030-ec-843935a-sn-012579-w-05-91.jpg)

Nr. 22 – Hauptnetzteil 92X3049 (Procond, 42/88) mit Steckplatz-Symbolleiste, vor und nach der Grobreinigung

![Hauptnetzteil verstaubt, mit Symbolleiste 1–8](fotos/22-netzteil-92X3049/01-hauptnetzteil-verstaubt-mit-symbolleiste-1-8.jpg)

![Hauptnetzteil nach Grobreinigung](fotos/22-netzteil-92X3049/02-hauptnetzteil-nach-grobreinigung.jpg)

![Typenschild 92X3049 mit Werten ohne und mit 92X3030](fotos/22-netzteil-92X3049/03-typenschild-92x3049-mit-werten-ohne-und-mit-92x3030.jpg)

![Erweiterungsbuchse für das Zusatzmodul 92X3030](fotos/22-netzteil-92X3049/04-erweiterungsbuchse-fuer-das-zusatzmodul-92x3030.jpg)

![Ausgangsstecker zur Backplane](fotos/22-netzteil-92X3049/05-ausgangsstecker-zur-backplane.jpg)

## Testprotokoll

### 14.12.2026 – Erstes Einschalten der Stromversorgung

Aufbau: Hauptnetzteil 92X3049 (Nr. 22) ohne Zusatzmodul 92X3030 (Nr. 21), alle Laufwerke und Karten ausgebaut, Schlüssel auf Manuell. Eingeschaltet zuerst über einen selbstgebauten Dim-Bulb-Tester (2 × 100 W Rotlichtlampe, wahlweise 100 W oder 200 W in Reihe zum Netz).

| Schritt | Aufbau | Beobachtung | Code (Funktion 11) | Bedeutung / Folgerung |
| --- | --- | --- | --- | --- |
| 1 | Nur Netzteil, 100 W Lampe, Netzstecker ein | Bedienfeld und Anzeige aktiv (Standby), Lampe dunkel, Achtung-LED an | 0000 000C | Notschalter-Schleife offen (laut midrange-l: „Unit emergency power off“) |
| 2 | Notschalter auf „Ein“ geschaltet | Code wechselt | 0000 BBBB | Batterie des Bedienfelds leer oder fehlt (Puffer-Akku wurde ausgebaut); nur Warnung |
| 3 | „Netz Ein“ gedrückt, 100 W Lampe | Lampe blitzt kurz auf, Relais klickt, großer Lüfter läuft kurz an, dann Abschaltung | 0000 000B | vermutlich fehlendes Power Good, weil die Regler-Karte nicht steckte (unbelegt) |
| 4 | + Regler-Karte 92X3027 (Nr. 5) in Steckplatz 1 | Lampe leuchtet etwas länger, dann Abschaltung | 0000 0008 | vermutlich Unterspannung durch die Lampe (unbelegt) |
| 5 | wie 4, Lampen auf 200 W | Netzteil bleibt an, „Netz Ein“-LED grün, Lüfter laufen, Lampen dunkel; +24 V an den Laufwerksanschlüssen = 24,5 V | 0000 EEEE | Stromversorgung OK; laut 9401-Service-Information: IPL 1 im Service-Prozessor fehlgeschlagen |
| 6 | + Prozessorkarte (Nr. 4) und Speicherkarte (Nr. 17), 200 W Lampe | Abschaltung | 0000 000E | vermutlich wieder Unterspannung durch die Lampe (unbelegt) |
| 7 | wie 6, direkt am Netz | Netzteil läuft stabil, Lüfter ruhig | 0000 EEEE | unverändert; vermutlich fehlt die Ladequelle (Festplatte), von der der Service-Prozessor lädt (unbelegt) |
| 8 | + Zusatzmodul 92X3030 (Nr. 21), erst über Lampe, dann direkt am Netz | kein Kurzschluss, Lampe normal, nichts auffällig, läuft am Netz stabil | 0000 EEEE | Modul ohne Fehler; ob es tatsächlich mitliefert, ist ohne Last noch nicht nachgewiesen |
| 9 | Karten wie im Original belegt (Regler 1, MFIOP #2615 in 2, #6140 in 3, Speicher, Prozessor 8), Zusatzmodul, keine Laufwerke, direkt am Netz | IPL läuft an: C100 B111 → C101 B111 → C103 B111 → C100 B1EF, dann Stopp mit Achtung-LED | 2615 B3E9 | Prozessor, Speicher und Service-Prozessor arbeiten (C1xx = IPL-Fortschritt). B3E9 laut midrange-l: ungültige Systemkonfiguration beim IPL erkannt, gemeldet vom MFIOP 59X4819; vermutlich weil keine Platte/Ladequelle angeschlossen ist |
| 10 | wie 9, zusätzlich alle Platten-Einschübe angeschlossen | gleiche Zwischenschritte wie 9 | 2615 B3E9 | fehlende Platten waren nicht die Ursache; Verdacht: MFIOP #2615 (aus der zweiten Maschine, gehört zur E10-Generation) passt nicht zur B-Prozessorkarte FN2508; ursprünglich vermutlich MFIOP #2507 |
| 11 | wie 10, aber MFIOP #2507 (Nr. 23) statt #2615 in Steckplatz 2 | IPL läuft weiter, Zugriffe auf Platten und Bandlaufwerk, dann Stopp mit B100 1934 | folgt | Ursache von B3E9 bestätigt: #2615 (E10-Generation) passt nicht zur B-Prozessorkarte; mit #2507 kommt der IPL über die Hardware-Prüfung hinaus; B1xx 1934 laut midrange-l: IPL-Befehl abgelehnt, LID auf der Ladequelle nicht gefunden (falsche Platte in Geräteposition 1) |
| 12 | Reihenfolge der Platten-Einschübe getauscht | Bandlaufwerk blinkt kurz, dann Abbruch | 2507 0001 | laut midrange-l: MFIOP hat einen Fehler erkannt, Details stehen als Unit Reference Code in Funktion 12; Ladequelle muss bei 9404 B/D/E/F in Geräteposition 1 (unterste) stecken, übrige Platten werden über die Seriennummer zugeordnet |
| 13 | erneuter Start nach 2507 0001, Bandlaufwerk Nr. 13 abgesteckt | IPL läuft weiter, LED „Prozessor aktiv“ blinkt | C600 4006 | C6xx = Licensed Internal Code wird geladen; Prozessor arbeitet, System lädt von der Ladequelle; 2507 0001 wurde damit sehr wahrscheinlich vom defekten Bandlaufwerk Nr. 13 ausgelöst |
| 14 | Fortsetzung von 13, ohne Konsole | IPL endet, Achtung-LED an, „Prozessor aktiv“ blinkt gelegentlich | A600 5004 | Konsole nicht gefunden (midrange-l: „A6005004 – Can't find console“). Erwartetes Ende: Licensed Internal Code ist geladen, System wartet auf ein Twinax-Terminal an Port 0 / Adresse 0 des #6140 |

#### Fotos vom Testlauf

| | | |
|---|---|---|
| ![0000 000C](fotos/23-testlauf-2026-12-14/01-0000-000C-notschalter.jpg)<br>1: `0000 000C` Notschalter | ![0000 BBBB](fotos/23-testlauf-2026-12-14/02-0000-BBBB-batterie.jpg)<br>2: `0000 BBBB` Batterie | ![0000 000B](fotos/23-testlauf-2026-12-14/03-0000-000B.jpg)<br>3: `0000 000B` |
| ![0000 0008](fotos/23-testlauf-2026-12-14/04-0000-0008.jpg)<br>4: `0000 0008` | ![0000 EEEE](fotos/23-testlauf-2026-12-14/05-0000-EEEE-netz-ein.jpg)<br>5: `0000 EEEE`, Netz Ein grün | ![C100 B111](fotos/23-testlauf-2026-12-14/06-C100-B111.jpg)<br>9: `C100 B111` |
| ![C101 B111](fotos/23-testlauf-2026-12-14/07-C101-B111.jpg)<br>9: `C101 B111` | ![C103 B111](fotos/23-testlauf-2026-12-14/08-C103-B111.jpg)<br>9: `C103 B111` | ![C100 B1EF](fotos/23-testlauf-2026-12-14/09-C100-B1EF.jpg)<br>9: `C100 B1EF` |
| ![2615 B3E9](fotos/23-testlauf-2026-12-14/10-2615-B3E9.jpg)<br>9/10: `2615 B3E9` | ![Kartenkäfig](fotos/23-testlauf-2026-12-14/11-kartenkaefig-bestueckt.jpg)<br>Kartenkäfig bestückt | ![B100 1934](fotos/23-testlauf-2026-12-14/12-B100-1934.jpg)<br>11: `B100 1934` |
| ![2507 0001](fotos/23-testlauf-2026-12-14/13-2507-0001.jpg)<br>12: `2507 0001` | ![A600 5004](fotos/23-testlauf-2026-12-14/14-A600-5004.jpg)<br>14: `A600 5004` | |

Ergebnis: Hauptnetzteil, Regler-Karte, Bedienfeld und Notschalter funktionieren. Kein Kurzschluss, Siebelkos haben das Einschalten nach langer Lagerung überstanden. Die Bedeutung von 000B, 0008, 000E für die 9404-B-Serie ist nicht dokumentiert gefunden; Service-Unterlagen zum 9404 werden noch gesucht.

Stand am Ende des Abends: Die Maschine lädt mit MFIOP #2507, richtiger Ladequelle in Geräteposition 1 und ohne das defekte Bandlaufwerk Nr. 13 den Licensed Internal Code und wartet auf die Konsole (A600 5004). Nächste Schritte: Twinax-Konsole besorgen (Terminal 3477/3486/3487 oder USB-Twinax-Adapter) und an Port 0 / Adresse 0 des #6140 anschließen; Puffer-Akku des Bedienfelds ersetzen (BBBB); zweites Bandlaufwerk (Nr. 24) identifizieren und testen; Ladequelle (Seriennummer der untersten Platte) im Inventar vermerken.

## Restaurierungs-Checkliste

Die Reihenfolge ist so gewählt, dass Sicherungen vor jedem Schritt kommen, der sie unmöglich machen würde.

- [ ] Jedes Teil fotografieren: PN, FN, CA, EC-Level, Label-Code notieren
- [ ] Originale V1R1-Kartenkombination zusammenhalten, neuere Karten als Reserve
- [ ] Platinen aus Kassetten ausbauen, Batterien (z. B. am Service-Prozessor) entfernen
- [ ] Papier-Labels und EPROM-Fenster abkleben
- [ ] Platinen waschen: warmes Wasser mit Spüli, Nachspülen mit destilliertem Wasser, kein Ultraschall bei Quarzen
- [ ] Mit Isopropanol nachspülen, ausblasen, 24–48 h bei ca. 50 °C trocknen
- [ ] Netzteil, Laufwerke und Bedienfeld nur trocken reinigen
- [ ] Rost am Rahmen behandeln, solange das Gehäuse leer ist
- [ ] Netzteil prüfen: Elkos und RIFA-Kondensatoren, bei Verdacht tauschen
- [ ] Festplatten auf freien Lauf prüfen; Daten/V1R1-Image sichern, bevor etwas neu initialisiert wird
- [ ] Karten in die ursprünglichen Steckplätze einbauen
- [ ] Twinax-Konsole am Workstation-Controller anschließen
- [ ] Erster Start: Schlüssel auf „Manuell“, Netz Ein, SRC-Codes im Feld „Daten“ notieren
- [ ] Modell prüfen mit `DSPSYSVAL QMODEL`

## Offene Punkte

- Welches Modell genau (B10 oder B20)? Ergibt sich aus der Prozessorkarte.
- In welchen Steckplätzen saßen die Karten ursprünglich?
- Ist FN6152 tatsächlich der EIA-232/V.24-Adapter?
- Welche Karten sind neuere Revisionen, und laufen sie unter V1R1?
- Speicherkarte der zweiten Maschine (E10) fehlt: bei 9404-Exx steckt der Hauptspeicher auf eigenen Karten (#3120 8 MB, erweiterbar mit #3121, oder #3122 32 MB, maximal zwei). Die Prozessorkarte FN 2532 (Nr. 16) hat keinen Hauptspeicher an Bord; ihre 20 Bausteine 37F5478 sind vermutlich Cache/Steuerspeicher (unbelegt). Vielleicht zusammen mit den fehlenden Platten der E10. Nur relevant für einen späteren Wiederaufbau der E10.

## Platten unter Linux sichern

Alle drei Platten wurden vor dem ersten Einbau unter Debian 13 mit einem Adaptec AHA-2940U2W gesichert. CISC-AS/400-Platten haben **520-Byte-Sektoren**; `dd` mit 512-Byte-Blöcken funktioniert daher nicht, `sg_dd` aus sg3-utils schon. Die Abbilder lassen sich mit keinem Emulator oder Dateisystemtreiber öffnen, eignen sich aber z. B. für ZuluSCSI/BlueSCSI im Modus `AS400_CISC`. Die Abbilder selbst werden hier nicht veröffentlicht, da sie Daten des früheren Betreibers enthalten.

Pakete installieren:

```
sudo apt install sg3-utils lsscsi gddrescue
```

Platte suchen:

```
lsscsi -g
```

Typ und Kapazität abfragen (Blockgröße muss 520 sein):

```
sudo sg_inq /dev/sgX
```

```
sudo sg_readcap /dev/sgX
```

Abbild erstellen:

```
sudo sg_dd if=/dev/sgX of=platte.img bs=520 bpt=64
```

Prüfsumme anlegen:

```
sha256sum platte.img > platte.img.sha256
```

EBCDIC-Texte grob sichtbar machen (Plausibilitätsprüfung):

```
iconv -f IBM273 -t UTF-8 -c platte.img | strings -n 8 > platte_ebcdic.txt
```

| Platte | Inventar | Blöcke à 520 Byte | Größe |
|---|---|---|---|
| IBM 0661371 (FC6105) | Nr. 10 | 625.356 | 325.185.120 Byte |
| IBM 0671S15 SN 32663 (FC6100) | Nr. 11 | 616.392 | 320.523.840 Byte |
| IBM 0671S15 SN 33901 (FC6100) | Nr. 12 | 616.392 | 320.523.840 Byte |

## Nächste Schritte

- **Konsole:** Twinax-Gerät an Port 0, Adresse 0 der 8-Port-Box am #6140. Vorhanden ist ein IBM PS/2 Model 50 mit einer 5250 Emulation Adapter/MC (69X6283), siehe [IBM-PS2-Model-50](../IBM-PS2-Model-50/). Es fehlen das Anschlusskabel (Original 69X6287) und die DOS-Emulationssoftware. Alternativen: echtes Terminal (3477/3486/3487) oder ASCII-Konsole über einen #6141 mit dem IBM 3152 (ob V1R1 das unterstützt, ist offen).
- **Puffer-Akku des Bedienfelds** ersetzen (`0000 BBBB`).
- **Notschalter** reinigen bzw. tauschen (Grünspan).
- **Zweites Bandlaufwerk** (Nr. 24, blauer Knopf, vermutlich aus der E10) identifizieren; liest es eventuell die QD6525-Bänder (QIC-525)?
- **Netzteile:** Ausgangselkos tauschen, Siebelkos messen, Feinreinigung.
- **Ladequelle** (Seriennummer der untersten Platte) dokumentieren.

## Quellen

- [blog.404.at – AS/400 9404: Diagnose der Netzteile 92X3049 & 92X3030](https://blog.404.at/articles/AS400-9404-Diagnose-der-Netzteile-92X3049-92X3030/)
- [midrange-l: SRC 2507-0001, B1xx 1934, Ladequelle in Geräteposition 1](https://archive.midrange.com/midrange-l/200202/msg01570.html)
- [midrange-l: 2615-B3E9, MFIOP 2507/2615, E10-Prozessor FC 2532](https://archive.midrange.com/midrange-l/200203/msg00486.html)
- [midrange-l: SRC 0000 000C (Unit emergency power off)](https://archive.midrange.com/midrange-l/200101/msg01110.html)
- [Try-AS/400: SRC 0000BBBB](https://try-as400.pocnet.net/wiki/SRC_0000BBBB)
- [IBM 9401 Service Information (bitsavers)](https://bitsavers.trailing-edge.com/pdf/ibm/as400/SY44-0038-01_AS400_9401_Service_Information_Version_2_199403.pdf)
- [ardent-tool: 5250 Emulation Adapter/A](https://www.ardent-tool.com/comms/5250.html)
