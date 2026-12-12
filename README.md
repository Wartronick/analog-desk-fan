🇺🇸 English | [🇧🇷 Português](README.pt-BR.md)

# Analog Desk Fan — Portable 120mm Multi-Purpose Fan (18650 + Linear Control)

A portable, multi-purpose **120mm 12V desk fan** powered by a single **18650** lithium-ion cell and controlled via a purely **linear analog speed regulator** (potentiometer + BD139 NPN transistor).

Designed for everyday maker and workshop tasks such as **auxiliary solder fume extraction** on electronics workbenches, **cooling RC cars/models**, and **quiet portable desktop airflow** — with **zero high-pitched PWM whine** at any speed.

### Power Architecture
`18650 Cell (3.7V–4.2V)` → `TP4056 Charger w/ Protection` → `MT3608 Step-Up (12.0V)` → `BD139 + Potentiometer` → `120mm 12V Fan`

> [!NOTE]
> **5V Fan Compatibility:** If you are using a **5V** fan instead of 12V, you can omit the MT3608 step-up module and connect the exact same BD139 + potentiometer regulator directly to the `OUT+` / `OUT-` pads of the TP4056.

---

## Repository Structure

| File / Folder | Description |
| :--- | :--- |
| [`README.pt-BR.md`](README.pt-BR.md) | Portuguese version of this README |
| [`docs/Esquematico_Fan_18650.md`](docs/Esquematico_Fan_18650.md) | Detailed technical guide and assembly steps (PT-BR) |
| [`docs/Esquematico_Fan_18650.pdf`](docs/Esquematico_Fan_18650.pdf) | Printable PDF schematic and bench reference (PT-BR) |
| [`3d-models/`](3d-models/) | Set of 8 `.3MF` files for the 120mm fan mount & electronics enclosure |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC-BY-4.0) |

---

## Bill of Materials (BOM)

* **1×** 120mm 12V DC Fan (e.g., 300 mA / 0.30 A — 2-, 3-, or 4-wire)
* **1×** 18650 Li-Ion battery cell (e.g., 2500 mAh)
* **1×** **TP4056** charger module **with protection** (6-pad version: `IN+/IN-`, `B+/B-`, `OUT+/OUT-`)
* **1×** **MT3608** Step-Up (Boost) DC-DC converter module (calibrated to `12.0V`)
* **1×** **BD139** NPN medium-power transistor
* **1×** Linear potentiometer (`10 kΩ` to `50 kΩ`)
* *(Optional)* **1×** **1N4007** or **1N4148** flyback diode (in parallel with the fan) and **1×** `100 Ω`–`330 Ω` resistor in series with the BD139 Base
* 3D-printed parts from [`3d-models/`](3d-models/)

---

## Electrical Schematic (12V Version with MT3608 Step-Up)

```mermaid
graph LR
    subgraph BAT["1. 18650 Battery"]
        BAT_POS["+ (3.7V - 4.2V)"]
        BAT_NEG["- (GND)"]
    end

    subgraph TP["2. TP4056 Module (Protected)"]
        B_PLUS["B+"]
        B_MIN["B-"]
        OUT_P["OUT+"]
        OUT_N["OUT- (GND)"]
    end

    subgraph MT["3. MT3608 Step-Up Module"]
        VIN_P["VIN+"]
        VIN_N["VIN-"]
        VOUT_P["VOUT+ (12.0V)"]
        VOUT_N["VOUT- (GND)"]
    end

    subgraph REG["4. Analog Speed Regulator"]
        POT["Potentiometer (10kΩ - 50kΩ)"]
        BD["BD139 Transistor (NPN)"]
        FAN["12V Fan (Red and Black wires)"]
    end

    %% Battery to TP4056
    BAT_POS ==>|Solder| B_PLUS
    BAT_NEG ==>|Solder| B_MIN

    %% TP4056 to MT3608
    OUT_P ==>|Protected 3.7V| VIN_P
    OUT_N ==>|GND| VIN_N

    %% MT3608 to Speed Regulator
    VOUT_P ==>|"12V Positive"| FAN
    VOUT_P ==>|"End 1 - 12V"| POT
    VOUT_N ==>|"GND"| POT
    VOUT_N ==>|"GND - Emitter Pin 1"| BD

    %% Internal Regulator Connections
    POT --->|"Center Pin - Wiper"| BD
    FAN ==>|"Return - Black Wire"| BD
```

> [!IMPORTANT]
> **Mandatory calibration before connecting the regulator:**  
> With the 18650 battery connected to the TP4056 and **before** soldering the BD139 or the fan, probe `VOUT+` and `VOUT-` on the **MT3608** module with a multimeter and turn the trimpot screw until the output reads **exactly 12.0V**.

---

## BD139 Transistor Pinout

Hold the **BD139** with the printed face toward you and the leads pointing downward:

| Pin | Name | Circuit Connection |
| :--- | :--- | :--- |
| **1 (Left)** | **Emitter (E)** | Connect directly to `VOUT-` (GND) on the MT3608 |
| **2 (Middle)** | **Collector (C)** | Connect to the **Black (`-`)** wire of the 12V fan |
| **3 (Right)** | **Base (B)** | Connect to the **Center Pin (Wiper)** of the potentiometer |

*Connect the two outer terminals of the potentiometer to `VOUT+` (12V) and `VOUT-` (GND). If turning the knob clockwise decreases speed instead of increasing it, simply swap the two outer potentiometer wires.*

---

## Fan Wiring (2-, 3-, or 4-Wire Fans)

* **Red Wire (`+`):** Connect directly to `VOUT+` (12V).
* **Black Wire (`-`):** Connect to the **Collector (Pin 2)** of the BD139.
* **RPM / TACH Sensor Wire (typically Yellow, White, or Green):** Leave **disconnected and insulated**.
* **PWM Wire on 4-wire fans (typically Blue):** Leave **disconnected and insulated** (or tie to `VOUT+` alongside the Red wire if your specific fan requires a high PWM signal to start).

---

## Power Consumption, Runtime & Thermal Notes (12V / 300 mA Fan)

* **Battery Draw:** At full speed (`12V × 0.30A = 3.6W`), assuming ~85% MT3608 boost efficiency, the current drawn from the 18650 cell at 3.7V is roughly **1.14 A** — safe for standard 18650 cells and well below the TP4056 overcurrent protection cutoff (2.5 A–3.0 A).
* **Estimated Runtime (2500 mAh 18650 cell):**
  * **Full Speed (12V):** ~**2h 10m** continuous operation.
  * **Medium Speed (~7V–8V):** ~**4 to 5 hours** continuous operation.
* **BD139 Thermal Behavior:** At intermediate speeds (~7V across the fan), the transistor drops the remaining voltage as heat and can warm up slightly (~50 °C–60 °C). Position the BD139 in the fan's airflow path or attach a small optional aluminum heatsink.

---

## 3D-Printed Parts (`3d-models/`)

| File | Role | Approximate Dimensions (mm) |
| :--- | :--- | :--- |
| `fan  Mount.3MF` | Main body / 120mm fan mount | 161.0 × 127.0 × 27.5 |
| `Fan Guard.3MF` | 120mm front grille / air deflector shroud | 127.0 × 127.0 × 27.0 |
| `Box.3MF` | Electronics base enclosure | 129.0 × 50.0 × 25.0 |
| `Box Cover.3MF` | Bottom enclosure cover | 125.0 × 46.0 × 1.5 |
| `Arm 1.3MF` | Right support arm | 50.0 × 114.9 × 6.0 |
| `Arm 2.3MF` | Left support arm | 50.0 × 114.9 × 6.0 |
| `Nut.3MF` | Tightening knob / nut | 16.0 × 39.9 × 39.9 |
| `arm.3MF` | Step-up module bracket / baffle | 43.7 × 7.2 × 2.0 |

> [!NOTE]
> **Third-Party 3D Models Notice:**  
> The `.3MF` files inside [`3d-models/`](3d-models/) are third-party community 3D models for a 120mm fan mount (original creator and source link pending confirmation). They are **not** covered by this repository's `CC-BY-4.0` license and remain subject to their original author's terms. Proper attribution will be added once the original upload is verified, or the files can be removed upon request.

---

## Build Photos

*Physical build photos coming soon.*

---

## License

All original documentation, schematics, and wiring guides in this repository are licensed under the **Creative Commons Attribution 4.0 International License (CC-BY-4.0)** — see [`LICENSE`](LICENSE) for the full text.

Third-party `.3MF` 3D model files in [`3d-models/`](3d-models/) retain their respective original author's license and are excluded from this repository's `CC-BY-4.0` license.
