# Recherche

Dieser Bereich dient zur Übersicht der Recherche Ergebnisse für die verwendeten Komponenten des Automodells.

Die Komponenten haben eine eigene Unterseite im Wiki, in welcher alle Rechercheergebnisse und Möglichkeiten hinterlegt sind.

**Erläuterung Formatierung:** Die Formatierung gilt für alle detaillierten Komponentenseiten.
- **Fett:** Genutzt im finalen Kit Vorschlag
- normal: relevante Option, aber in keinem Kit Vorschlag
- *kursiv*: Option die "irrelevant" geworden ist (Historie, aber nicht realistisch / möglich)

Hier werden lediglich die besten Zusammenstellungen der Komponente festgehalten und zu einem gemeinsamen Kit mit den Relevanten Informationen zusammen geführt.


# Kit 1 - Mikrocontroller (Teensy) + eigene Platine 
| Komponente | Beschreibung | Bestellung / Link | Preis | Begründung der Auswahl | Details/Datenblatt | Notizen | Pflicht |
| :--------: | :-------: | :---------------: | :---: | :--------------------: | :-----: | :-----:| :------: |
| [Chassi (Rar Kit)](Recherche‐Autokit)              | M210R - Car Racing Kit | [RC-Kleinkram](https://www.rc-kleinkram.de/detail/index/sArticle/49844) | 159,99€ | - Preisleistung <br> - gute Bewertungen <br> - Ackermannlenkung, Bodenplatte, Reifen | [RC-Kleinkram](https://www.rc-kleinkram.de/detail/index/sArticle/49844) | - fertig Bausatz <br> - Alternative Kit Möglichkeiten | &check; |
| Motorritzel                   | Motorritzel| [RC-Kleinkram](https://www.rc-kleinkram.de/products/01-305716) | 4,99€ | - passt <br> - kleine Zahnanzahl | [RC-Kleinkram](https://www.rc-kleinkram.de/products/01-305716) | - größe ggf. anpassen | &check; |
| Bumper (groß) | Bumper | [RC-Kleinkram](https://www.rc-kleinkram.de/detail/index/sArticle/50550) | 4,99 | - größerer Bumper als im Standard | X | X | &cross; |
| -                             | - | - | - | - | - | - | - |
| [Kamera](Recherche‐Kamera)                        | Programmierbare Kamera | [OpenMV](https://openmv.io/products/openmv-cam-rt) <br> [Robotshop](https://eu.robotshop.com/de/products/openmv-cam-rt1062) <br> [Antratek](https://www.antratek.de/openmv-cam-rt) <br> [Mouser](https://www.mouser.de/ProductDetail/DFRobot/DFR1082?qs=HFfMDpzxxd1Gfroq4pLkTw%3D%3D) | 157,17€  | - Rechenstarker NXP Chip <br> - auf Kamera Programmierbar  | [Kamera Datenblatt](https://pdf1.alldatasheet.com/datasheet-pdf/view/587044/OMNIVISION/OV5640.html) <br>[NXP-Prozessor](https://cdn.shopify.com/s/files/1/0803/9211/files/IMXRT1060IEC.pdf?v=1681075136) | - WiFi Chip entfernen / absprechen | &check; |
| Kamerahalterung               | 3D Modelle der Kamera | [Modell 1](https://grabcad.com/library/tripod-1-4-20-1-2mm-styled-board-mount-1) <br> [Modell 2](https://grabcad.com/library/tripod-1-4-20-1-2mm-flat-board-mount-1) <br> [Modell 3](https://grabcad.com/library/gopro-1-2mm-board-mount-1) | 5€ | Mit Kamera mitgegeben | [OpenMV Downloads](https://openmv.io/products/openmv-cam-rt) | - 3D Druck zur Not per Unternehmen | &check; |
| -                             | - | - | - | - | - | - | - |
| Akku | 3 AH S3 Lipo | [Reichelt](https://www.reichelt.de/akku-pack-li-polymer-11-1-v-3000-mah-rd-xt-3000-s3-p336967.html?&trstct=pol_2&nbc=1) | 34,20€ | - ausreichen Stark für Motoren | [Datenblatt reichelt](https://www.reichelt.de/akku-pack-li-polymer-11-1-v-3000-mah-rd-xt-3000-s3-p336967.html?&trstct=pol_2&nbc=1)  | - Es braucht ein [Lipo Quard](https://www.reichelt.de/brandschutzbeutel-fuer-li-polymer-akkus-lipo-guard-p108492.html) | &check; | 
| [Geschwindigkeitsmessung Achse](Recherche‐Geschwindigkeitsmessung) | IR-Hindernisssensor  | [Reichelt](https://www.reichelt.de/arduino-ir-hindernissensor-2-40-cm-38-khz-ard-line-finder2-p282521.html) | 2 x 3,20€ = 6,40€ | - Messung der Achsengeschwindigkeit <br> - vorhandene Löche nutzbar | [Datenblatt](https://cdn-reichelt.de/documents/datenblatt/C200/ST1081.pdf) | - zur Not mit Weiß und Schwarz nachhelfen | &check; |  
| [Prozessor - Board](Recherche‐Prozessor‐Board)             | Teensy 4.1 | [Reichelt](https://www.reichelt.de/teensy-4-1-usb-mit-header-teensy-4-1-h-p318654.html) | 44,95€ | - Rechenstark <br> - viele Pins <br> - gute Programmierung | [Teensy Datenblatt](https://www.pjrc.com/store/teensy41.html) | - Eigene Verkabelungsplatine (15€) | &check; |
| -                             | - | - | - | - | - | - | - |
| Verkabelungsboard | Selbst erstellte Platine zur Verkableung | ToDo | ca. 15€ | - eigene Designentscheidung <br> - kein Kabelsalat beim Teensy | X | - wird vorher gesteckt getestet | &check; |
| -                             | - | - | - | - | - | - | - |
| [Servo](Recherche‐Servo)                         | Reely Standard-Servo S2210 | [Conrad](https://www.conrad.de/de/p/reely-standard-servo-s2210-tg-digital-servo-getriebe-material-titan-stecksystem-jr-1590236.html) | 29,99€ | - funktionsfähigkeit bewiesen und gut! | [Conrad Technische Daten](https://www.conrad.de/de/p/reely-standard-servo-s2210-tg-digital-servo-getriebe-material-titan-stecksystem-jr-1590236.html) | - bestehender Servo <br> Kit Kompatibilität prüfen! | &check; |
| [Motor](Recherche‐Motor‐ESC)                         | Pichler Boost 18S | [Conrad](https://www.conrad.de/de/p/pichler-boost-18s-flugmodell-brushless-elektromotor-kv-u-min-pro-volt-3000-1534657.html) | 43,00€ | - erfüllt realistische Leistungsanfroderungen | [Conrad Technische Daten](https://www.conrad.de/de/p/pichler-boost-18s-flugmodell-brushless-elektromotor-kv-u-min-pro-volt-3000-1534657.html) | - Leistungsstärkerer Motor bei Bedarf nachbestellen | &check; | 
| [Motor Regler - ESC](Recherche‐Motor‐ESC)            | Pichler Pulsar B-30 | [Conrad](https://www.conrad.de/de/p/pichler-pulsar-b-30-automodell-brushless-fahrtregler-belastbarkeit-max-a-40-a-3204131.html) | 22,95€ | - Sollte gewählten Motor ansteuern können | [Datenblatt](https://asset.conrad.com/media10/add/160267/c1/-/gl/003204131ML00/bedienungsanleitung-3204131-pichler-pulsar-b-30-automodell-brushless-fahrtregler-belastbarkeit-max-a-40-a.pdf) | Bei neuem Motor ggf. neuer ESC nötig | &check; |
| [Relais](Recherche‐Komponentensammlung) | Relais zum Abschlaten der Motoren | [Conrad](https://www.conrad.de/de/p/shr-4141b-shr-12vdc-f-c-5pin-kfz-relais-12-v-dc-80-a-1-wechsler-1433311.html) | 4,29€ | - ermöglicht Abschalten durch Schalter | [Datenblatt](https://asset.conrad.com/media10/add/160267/c1/-/en/001433311DS00/datenblatt-1433311-shr-4141b-shr-12vdc-f-c-5pin-kfz-relais-12-vdc-80-a-1-wechsler.pdf) | ggf. anpassen bei stärkeren Motoren | &check; |
| Kabelkomponenten | Alle Kompontenen zur Verkabelung | [Anschlussleitung](https://www.conrad.de/de/p/as-schwabe-30040-anschlussleitung-1-x-1-5-mm-blau-1-st-2484791.html) <br> [Anschlussleitung](https://www.conrad.de/de/p/as-schwabe-30041-anschlussleitung-1-x-1-5-mm-rot-1-st-2484792.html) <br> [XT-60 Buchse](https://www.conrad.de/de/p/reely-re-6702318-akku-buchse-xt60-vergoldet-1-st-2234106.html) <br> [XT-60 Stecker](https://www.conrad.de/de/p/reely-re-6586515-akku-stecker-xt60-3-5-mm-zum-loeten-1-st-2195505.html) <br> [Jumper Kabel](https://www.conrad.de/de/p/joy-it-rb-cb1-025-jumper-kabel-raspberry-pi-13x-drahtbruecken-buchse-13x-drahtbruecken-buchse-30-00-cm-bunt-inkl-pins-1192229.html) | 5,99€ <br> 5,99€ <br> 1,79€ <br> 1,49€ <br> 3,49€ | notwendige Leitungen / Kabel | X | X | &check; |
| Klettband | Klettband zur Akkubefestigung | [Conrad](https://www.conrad.de/de/p/toolcraft-kl50x1000c-klettband-zum-aufkleben-haft-und-flauschteil-extrastark-l-x-b-1000-mm-x-50-mm-schwarz-1-m-419956.html) | 5,49€ | - ermöglicht befestigen vom Akku | X | X | &cross; |
| -                             | - | - | - | - | - | - | - |
| [Geschwindigkeitsmessung Auto](Recherche‐Geschwindigkeitsmessung)  | Optical Flow Sensor | [Mouser](https://www.mouser.de/ProductDetail/Pimoroni/PIM453?qs=PzGy0jfpSMuJnlsymXyulA%3D%3D) | 22,32€ | - Messbare Fahrzeuggeschwindigkeit <br> - 2 Achsen messbar | [Datenblatt](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/306/PIM453_Web.pdf) | - **Funktionsfähigkeit verfizieren!** <br> - ggf. später alternatives System | &check; |
| [Distanzmesser](Recherche‐Distanzmesser)                 | ToF Distanzsensor | [Mouser](https://www.mouser.de/ProductDetail/DFRobot/SEN0245?qs=sGAEpiMZZMu3sxpa5v1qrnJwz0aRf2JjCIBsnGk%2FV54%3D) | 12€ | - günstig + präzise | [Datenblatt](https://www.mouser.de/datasheet/2/830/en_DM00279086-2488743.pdf) | - Ansteuerung von mehreren (3) verifizieren | &check; |
| [Spannungswandler](Recherche‐Komponentensammlung)              | Buck Converter | [Mouser](https://www.mouser.de/ProductDetail/DFRobot/DFR0379?qs=5aG0NVq1C4zPqXmLzkhO%252Bg%3D%3D) | 2 x 4,56€ = 9,12€ | - funktionsfähigkeit bestätigt | [Dateblatt](https://www.mouser.com/pdfDocs/ProductOverview-DFRobot-DFR0379.pdf) | - gleicher wie letztes mal <br> - ggf. 2 Stück | &check; |
| [IMU (Inertiale Messeinheit)](Recherche‐IMU)   | IMU | [Mouser](https://www.mouser.de/ProductDetail/DFRobot/SEN0142?qs=Zcin8yvlhnO0Rr0B1JJGiw%3D%3D) | 9,21€ | - bekannt <br> - beschleunigung + orientiertswerte | [Datenblatt](https://wiki.dfrobot.com/6_DOF_Sensor-MPU6050__SKU_SEN0142_) | - einer liegt auf Kamera | &check; |
| [An-Ausschalter](Recherche‐Komponentensammlung)                | Schalter | [Mouser](https://www.mouser.de/ProductDetail/E-Switch/RA1113112R?qs=QtyuwXswaQh2BdIH9uXjxQ%3D%3D&mgh=1) | 0,64€ | - klein günstig | [Schalter Datenblatt](https://www.mouser.de/datasheet/2/140/RA1113112R-3457780.pdf) | - Relais für Motorcut notwendig [Conrad](https://www.conrad.de/de/p/shr-4141b-shr-12vdc-f-c-5pin-kfz-relais-12-v-dc-80-a-1-wechsler-1433311.html) | &check; |
| I2C IO Expander | I2C 16 Channel IO Expander | [Mouser](https://www.mouser.de/ProductDetail/Adafruit/732?qs=GURawfaeGuDsiwNCtfEn8A%3D%3D) | 6,46€ | X | [Mouser](https://www.mouser.de/ProductDetail/Adafruit/732?qs=GURawfaeGuDsiwNCtfEn8A%3D%3D) | - ermöglicht Button und Dipswitch Anschluss | &check; |
| Dip Switch              | Dip - Schalter 8 | [Mouser](https://www.mouser.de/ProductDetail/Omron-Electronics/A6E-4104-N?qs=vyIerDHf%2FmnUMcEVNFBydA%3D%3D) | 2,02€ | - 8 Schalter für mehr konfiguration | [Datenblatt](https://www.mouser.de/datasheet/2/307/en-a6en-770042.pdf) | - ggf. bei Platinenkauf auflöten lassen | &check; |
| Poti                    | Poti | [Mouser](https://www.mouser.de/ProductDetail/Same-Sky/PTN091-V20125K1A?qs=IKkN%2F947nfALKHfKrEz9tw%3D%3D) | 2 x 1,82€ = 3,64€ | - aussreichend | [Datenblatt](https://www.mouser.de/datasheet/2/1628/ptn09x-3510641.pdf) | - ggf. bei Platinenkauf auflöten lassen | &check; 
| [LED-Stribes-Anzeige](Recherche‐Komponentensammlung)           | 8 LED Modul | [Mouser](https://www.mouser.de/ProductDetail/Adafruit/1426?qs=GURawfaeGuCyJzBXJgG/Lg%3D%3D) | 5,35€ | - Streifen einfach an Platine anlötbar| [Mouser](https://www.mouser.de/ProductDetail/Adafruit/1426?qs=GURawfaeGuCyJzBXJgG/Lg%3D%3D) | X | &cross; |
| [Display](Recherche‐Display)   | 392-CSANAVIDISPLAY1 | [Mouser](https://www.mouser.de/ProductDetail/ANAVI-Technology/CS-ANAVI-DISPLAY-1?qs=eP2BKZSCXI7%2F7KnedQ%252Barg%3D%3D) | 6,26€ | - günstig und kleint <br> - reicht aus | [Datenblatt](https://www.mouser.de/datasheet/2/1135/Crowd_Supply_01202021_ANAVI-2066754.pdf) | - nur bei Bedarf einbauen | &cross; | 
| -                             | - | - | - | - | - | - | - |
| [Display](Recherche‐Display)                      | 1,3 Zoll OLED I2C | [Az-Delivery](https://www.az-delivery.de/products/1-3zoll-i2c-oled-display) | 8,49 | - günstig + klein <br> - reicht aus | [Datenblatt](https://www.az-delivery.de/products/1-3zoll-i2c-oled-display) | - sollte Lininen anzeigen können <br> - [Mouser Äquivalent](https://www.mouser.de/ProductDetail/SparkFun/LCD-23453?qs=dbcCsuKDzFWY6i0I%252BKeCWA%3D%3D) | &cross; |
| -                             | - | - | - | - | - | - | - |
| [WiFi](Recherche‐Komponentensammlung)                          | X | X | X | X | X | - auf Kamera vorliegend  | &cross; |
| [Räder / Reifen](Recherche‐Räder‐Reifen)                | inkludiert im M210R - Car Racing Kit | X | X | X | X | - ggf. Eigenbau <br> - ggf. Alternative kaufen | &cross; |



**Gesamtkosten:** 593,27€ (Stand 29.08.2024)

### Vorteile:
- Eigene Platine bietet zuverlässigkeit und es liegt in der **eigenen Kontrolle (Veränderungen möglich)**
- Mikrocontroller basiert 
- Programmierung in C, C++ / Mikro Python | Teensy: Matlab Simulink
- Programmierumgebung Teensy: Arduino IDE, Plattform IO, [MCU Expresso](https://de.scribd.com/document/479726952/MCUXpresso-Instructions)
- Programmierumgebung Kamera: OpenMV IDE für CAM
- Eigene Kameraauswertung auf Camerachip selbst möglich (viel einfacher als bei Pixy)
- Leistungsstarkes Chassis + Hardwaregrundlage (Motor...)
- Vollständige Sensorik + optionale Sensorik
- Vergleichbare Leistung wie Single Board Computer - Kamera Chip + Tennsy zusammen!
- Einzelbauteile ersetzbar
- System 1 zu 1 mit vorhandener Pixy kompatibel

### Nachteile:
- hoher Montageaufwand (6h Aufbauphase)
- Vereinzelnte Komponenten müssen verifiziert werden (Optical Flow Sensor, Distanzmesser)
- keine Informationen über die Rad / Motorgeschwindigkeit -> Nur Geschwindigkeit des gesamten Autos in 2 Diemension
- Kamera WiFi Chip ggf. abmontieren
- 1 Bohrung durch Karbonfaser

### Bedingungen / Schritte / Weiteres:
- Absprache mit NXP wegen WiFi Chip auf Kamera
- Keine offizielle Platine - HW-Kit enthällt aber Schaltpläne und Kaufmöglichkeit
- Sensoraustausch vor Bestellung des Kits möglich
- 3D Druck notwendig für Halterung der Kamera (Dateien verfügbar)

<br>
<br>


# Kit 2 - Singel Board Computer
### Unterschiede:
- Prozessor
- Kamera
    - Kamerahalterung
    - WiFi
    

| Komponente | Beschreibung | Bestellung / Link | Preis | Begründung der Auswahl | Details | Notizen | Pflicht |
| :--------: | :----------: | :---------------: | :---: | :--------------------: | :-----: | :-----: |:------: |
| Prozessor - Board             | DEBIX Model A | [Conrad](https://www.conrad.de/de/p/debix-model-a-2-gb-4-x-1-8-ghz-2625844.html) | 69,99€ | - Pi ähnlich <br> - Rächenstärker als typische Mikrocontroller <br> - OS ermöglicht Nutzung von OpenCV | [Technische Daten](https://www.conrad.de/de/p/debix-model-a-2-gb-4-x-1-8-ghz-2625844.html#modal-productTechDataOffCanvasFlyout) | - hat inkludiertes WiFi | &check; |
| Kamera                        | ? | ? | ? | ? | ? | ? | &check; |
| Kamerahalterung               | ? | ? | ? | ? | ? | ? | &check; |
| WiFi                          | X | X | X | X | X | - im SBC integriert | &cross; |