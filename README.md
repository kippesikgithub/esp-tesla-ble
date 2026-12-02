# esp-tesla-ble
Ble controll over your Tesla via Esp32  
ESP32 TTGO LCD  
2 dashboards, switch by using button 1 on esp32 ttgo lcd  
<img width="632" height="358" alt="image" src="https://github.com/user-attachments/assets/fad92419-eda5-4b83-8c9d-72355a6ccc00" />  
<img width="613" height="358" alt="image" src="https://github.com/user-attachments/assets/840c8db9-02e2-435f-beb6-45901d9d5291" />  

## ESPHOME Config
use esp-tesla-ble-display.yaml for **esp32 ttgo with lcd**  
use esp-tesla-ble.yaml for **generic esp32 without screen**  

# 🚗 Tesla BLE Display voor LilyGO TTGO T-Display (ESPHome)

Een compact, draadloos statusscherm voor je Tesla op basis van een **LilyGO TTGO T-Display (ESP32)** en **ESPHome**. Dit project maakt rechtstreeks via **Bluetooth Low Energy (BLE)** verbinding met je auto—zonder afhankelijk te zijn van cloud-API's—en biedt **twee overzichtelijke dashboards** waartussen je met één druk op de knop wisselt.

---

## ✨ Functionaliteit

* **Directe BLE-verbinding:** Maakt gebruik van de [esphome-tesla-ble](https://github.com/PedroKTFC/esphome-tesla-ble/) packages om lokaal en snel gegevens uit je Tesla uit te lezen.
* **Twee scherminterfaces (Pagina 1 & Pagina 2):**
  * **Pagina 1 – Klassiek Overzicht:** Toont een afbeelding van de auto (die automatisch dimt bij geen verbinding), vergrendelingsstatus, BLE-verbindingsindicator, groot batterijpercentage, laadstatus, klimaatinstelling/binnentemperatuur en een kleurgecodeerde batterijbalk onderaan.
  * **Pagina 2 – Modern Bento-Dashboard:** Voorzien van het TESLA-woordmerk, Bluetooth-statusicoon en een headerafbeelding (`tesla_header.png`), gecombineerd met vier overzichtelijke statuskaarten:
    1. **Batterij:** 5-segmenten batterij-icoon met actueel laadpercentage.
    2. **Laadstatus:** Duidelijke indicator voor *Aan het laden* / *Niet ladend*.
    3. **Klimaat:** Toont *Klimaat aan* met de ingestelde doeltemperatuur, of *Klimaat uit* met de actuele binnentemperatuur (in Nederlandse komma-notatie, bijv. `21,5°C`).
    4. **Vergrendeling:** Visueel hangslot met status (*Vergrendeld*, *Ontgrendeld* of *Offline*).
* **Fysieke paginawissel:** Met **Button 1** (`GPIO35`) op de TTGO T-Display schakel je direct tussen beide interfaces.
* **Home Assistant integratie:** Stelt naast de Tesla-entiteiten ook de schermverlichting (*Display backlight*), de knopstatus en geheugendiagnostiek (*Heap free* / *Heap largest block*) beschikbaar in Home Assistant.

---

## 🛠️ Benodigdheden

### Hardware
* **LilyGO TTGO T-Display v1.1** (ESP32 met geïntegreerd 1,14 inch ST7789 IPS LCD-scherm, resolutie `240×135` pixels).
* **USB-C kabel** en een 5V voeding (bijvoorbeeld een USB-poort in huis, op je bureau of in de auto).
* Optioneel: Een 3D-geprinte behuizing voor de TTGO T-Display.

### Software & Bestanden
* **ESPHome** (als add-on in Home Assistant of standalone via CLI).
* Een geconfigureerde **BLE-sleutel** in je Tesla (gekoppeld via `esphome-tesla-ble`).
* De volgende bestanden in jouw ESPHome-configuratiemap (meestal `/config/esphome/`):
  * `esp-tesla-ble-lcd.yaml` (de hoofdconfiguratie)
  * `secrets.yaml` (met je Wi-Fi-gegevens, `ble_mac_address` en `tesla_vin`)
  * `car_150x75.jpg` (auto-afbeelding voor Pagina 1, wordt geschaald naar `150×75` px)
  * `tesla_header.png` (header-afbeelding voor Pagina 2, wordt geschaald naar `150×45` px)

---

## ⚙️ Installatie & Configuratie

### 1. Bestanden klaarzetten
Kopieer `esp-tesla-ble-lcd.yaml` en de twee afbeeldingen (`car_150x75.jpg` en `tesla_header.png`) naar je ESPHome-map op je server of Home Assistant-installatie.

### 2. `secrets.yaml` instellen
Zorg dat je `secrets.yaml` de volgende gegevens bevat (naast je standaard Wi-Fi-gegevens):

```yaml
ble_mac_address: "AA:BB:CC:DD:EE:FF"
tesla_vin: "5YJ3E1EA1KF000000"
```

### 3. Sensor-ID's controleren (indien nodig)
Bovenaan het YAML-bestand staan onder `substitutions:` de sensor-ID's uit `packages/client.yml` van de `esphome-tesla-ble` repository gedefinieerd:

```yaml
substitutions:
  id_soc: charge_state         # Charge level (%)
  id_charging: charge_rate      # Charge rate (> 0 = aan het laden)
  id_climate: is_climate_on     # Climate aan/uit
  id_climate_temp: driver_temp  # Ingestelde temperatuur
  id_interior: internal_temp    # Binnentemperatuur
  id_locked: is_unlocked        # Vergrendeling (true = ontgrendeld)
  id_ble: ble_signal            # BLE signaalsterkte (RSSI)
  locked_means_true: "false"
```

> **Tip:** Geeft ESPHome tijdens het compileren een melding zoals `Couldn't find ID 'xxx'`? Open dan `packages/client.yml` in de [esphome-tesla-ble](https://github.com/PedroKTFC/esphome-tesla-ble/) repository, zoek de bijbehorende sensor op en vul het exacte ID in bij `substitutions:`.

### 4. Flashen naar de ESP32
1. Sluit de LilyGO TTGO T-Display via USB-C aan op je computer of Home Assistant-server.
2. Compileer en upload de configuratie vanuit ESPHome.
3. Na het opstarten maakt de ESP32 verbinding met Wi-Fi en zoekt hij via BLE naar je Tesla.

---

## 🎮 Bediening & Pinout

| Onderdeel | GPIO Pin | Functie |
| :--- | :--- | :--- |
| **Scherm (ST7789)** | `GPIO18` (CLK), `GPIO19` (MOSI) | SPI-aansturing van het `240×135` LCD-scherm (90° gedraaid) |
| **Backlight** | `GPIO4` | Achtergrondverlichting van het scherm (aan/uit via Home Assistant) |
| **Button 1** | `GPIO35` | Wisselt tussen **Pagina 1** (klassiek) en **Pagina 2** (Bento-dashboard) |

* **Schermoriëntatie aanpassen:** Staat het beeld op zijn kop in jouw behuizing? Verander dan onder `display:` de regel `rotation: 90` naar `270` (of `0` / `180`).
* **Geheugenbeheer:** Omdat de BLE-stack van de Tesla relatief veel RAM gebruikt op een standaard ESP32, staat `buffer_size` bewust op `25%`. Pas dit alleen aan als je zeker weet dat je voldoende vrij heap-geheugen overhoudt.

---

## Adding your Car
Follow the instructions about the VIN and MAC address from the original code owner.  
https://github.com/yoziru/esphome-tesla-ble  

## 🙏 Credits

* Gebaseerd op de geweldige [esphome-tesla-ble](https://github.com/PedroKTFC/esphome-tesla-ble/) packages van **PedroKTFC**.
