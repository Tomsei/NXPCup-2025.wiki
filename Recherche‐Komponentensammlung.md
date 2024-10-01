# Sammlung mehrerer Komponenten
Im folgenden werden alle Komponenten festgehalten, die verwändet werden, aber keine eigene Recherche Seite benötigen.

## LED-Stribes
Sammlung aller Relevanten Informationen zu LED-Stribes


### Nutzungsfall
- Mehr Fancy
- Binärdistplay (Debug Ausgaben)
- Bei voller Fahrt sichbar
### Funktionale Anforderungen
- 12 V LEDS (anschluss)
- kein zu hoher Stromverbrauch
- bei Tageslicht erkennbar
- wenige Pins zus Ansteuerung

| Name | Beschreibung | Vorteile | Nachteile | Kosten | Link | 
| :--: | :----------: | :------: | :-------: | :----: | :--: |
| NeoPixel 3094 | Einzel LEDS zum Löten auf eigene Platine | - klein + Position an entsprechende Komponenten | Nur bei eigener Platine | 27,85€ (100 LEDS - 10 Kits) | [Mouser](https://www.mouser.de/ProductDetail/Adafruit/3094?qs=SV%252B0z0o3NTt%2F2YK7E3w5Rg%3D%3D) |
| Adafruit 4691 | - einzelne LEDS | - montierbar auf eigner Platine | - nur bei eigener Platine <br> - teuer | 3,67€ | [Mouser](https://www.mouser.de/ProductDetail/Adafruit/4691?qs=DPoM0jnrROWxg7zGo0cOBA%3D%3D) | 
| **Adafruit 1423** | **- 8 LED Modul** | **- gut für eigene Platine <br> - mehrere LEDS** | **- nur bei eigener Platine** | **5,53€** | **[Mouser](https://www.mouser.de/ProductDetail/Adafruit/1426?qs=GURawfaeGuCyJzBXJgG/Lg%3D%3D)** | 
| 12V-NB-BLU-01M | 1m, 12-Volt LED Streifen | X | X | 12,33€ | [Mouser](https://www.mouser.de/ProductDetail/Inspired-LED/12V-NB-BLU-01M?qs=YCa%2FAAYMW03uW5nGqAGw7Q%3D%3D) |
| Eigennutzung | LED Streifen aus eigenem Vorrat verwenden | - muss nicht gekauft werden | - Bei Integration ins Kit sollten welche kaufbar sein | X | X |

<br>
<br>

## Kamerahalterung
Sammlung aller Relevanten Informationen zur Kamerahalterung
- Wird selbst entwickelt + gebaut
- Befestigung Chassi ungefähr am Autoschwerpunkt 

<br>
<br>

## Voltmeter / Ampermeter
Sammlung aller Relevanten Informationen zu Volt und Ampermeter

### Nutzungsfall
- Spannungsmessungen über einen eingebauten Sensor (Akkuladung...)
- Debugging Unterstützung

### Funktionale Anforderungen
- eingesetzte Spannungen können gelesen werden

<br>
<br>

## An-Ausschalter
Sammlung aller Relevanten Informationen zum An-Ausschalter

| Name | Beschreibung | Vorteile | Nachteile | Kosten | Link | weitere Infos |
| :--: | :----------: | :------: | :-------: | :----: | :--: | :-----------: |
| **On-Off Switch** | **Wippschalter** | **X** | **X** | **0,74€ + 4,29€** | **[Mouser](https://www.mouser.de/ProductDetail/E-Switch/RA1113112R?qs=QtyuwXswaQh2BdIH9uXjxQ%3D%3D&mgh=1)** | **- Relais notwendig [Conrad](https://www.conrad.de/de/p/shr-4141b-shr-12vdc-f-c-5pin-kfz-relais-12-v-dc-80-a-1-wechsler-1433311.html)**
| Not Aus | Not Aus Button für persönliches Modell | persönliche Präferenz | X | 8,49 + 4,29 | [Conrad](https://www.conrad.de/de/p/tru-components-not-aus-schalter-3-a-1-oeffner-ip40-1-st-2304758.html) | - Relais notwendig [Conrad](https://www.conrad.de/de/p/shr-4141b-shr-12vdc-f-c-5pin-kfz-relais-12-v-dc-80-a-1-wechsler-1433311.html) |
| Eigen Vorrat | Eigener Schalter | keine Bestellung notwendig | X | X | X | X |

<br>
<br>

## Spannungswandler
Sammlung aller Relevanten Informationen zum Spannungswandler

### Nutzungsfall
- Betreibung vom Servo
- Betrebiung vom Mainboard
### Funktionale Anforderungen
- Servo: Umwandulung auf 7.2V, 2A (auf Servo anpassen)
- Board: Umwandlung auf 5V, 4A (auf Board anpassen)
- Input 12V
- Energieeffizienz über 80 % (Hitzeentwicklung)

| Name | Beschreibung | Vorteile | Nachteile | Technische Details | Kosten | Link | 
| :--: | :----------: | :------: | :-------: | :----------------: | :----: | :--: |
| LM2596S DC-DC to 5V | 5V Wandler | X | X | - Gewicht: 22g <br> - Output 5.2V | 29.79$ | [Alexnld](https://alexnld.com/product/5pcs-lm2596s-dc-dc-24v-12v-to-5v-5a-step-down-power-supply-buck-converter-adjustable-usb-step-down-charging-module)| 
| **DFR0379** | **DC-DC Buck Converter** | **- bekannt + funktionsfhäig <br> - Output einstellbar** | **X** | **[Dateblatt](https://www.mouser.com/pdfDocs/ProductOverview-DFRobot-DFR0379.pdf)** | **4,56€** | **[Mouser](https://www.mouser.de/ProductDetail/DFRobot/DFR0379?qs=5aG0NVq1C4zPqXmLzkhO%252Bg%3D%3D)** |

<br>
<br>

## Wifi
Sammlung aller Relevanten Informationen zum WiFi

### Nutzungsfall
- Nur für Test und Debugging strecken
- keine Verwendung bei der Finalen Fahrt!

### Funktionale Anforderungen
- Übertragungsrate 100 MB/S
- Einfache Integration (USB-Stick...)




### WiFi Stick
| Name | Beschreibung | Vorteile | Nachteile | Technische Details | Kosten | Link | 
| :--: | :----------: | :------: | :-------: | :----------------: | :----: | :--: |
| TP-Link TL-WN823N | WLAN Mini USB Adapter | - klein + leicht | X | 300 Mbit/s <br> -7g Gewicht | 8,88€ | [Saturn](https://www.saturn.de/de/product/_tp-link-tl-wn823n-n300-1588537.html)
| **Integration auf anderer Komponente** | **Auf OpenMV Cam vorhanden** | **X** | **X** | **X** | **X** | **X** |

### WiFi Router
| Name | Beschreibung | Vorteile | Nachteile | Technische Details | Kosten | Link | 
| :--: | :----------: | :------: | :-------: | :----------------: | :----: | :--: |
| Eigennutzung | TP-Link Router | kein Kauf notwendig | ggf. nicht Leistungsstark | X | X | X |
