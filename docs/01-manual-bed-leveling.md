# Manual Bed Tramming with a Dial Indicator (Creality K2 Plus)

Before relying on automatic bed mesh compensation, mechanically leveling (tramming) the **350 × 350 mm** print bed of the **Creality K2 Plus** ensures the build plate is physically parallel to the gantry. This drastically reduces bed mesh variance and improves dimensional accuracy and first-layer adhesion.

> **💡 Why keep both methods?** You can perform this procedure manually via the Fluidd UI or automate the movements using the Klipper macro below. Because **Creality firmware updates overwrite `printer.cfg`**, keeping both the manual workflow and a backup copy of the macro in this repository ensures you never lose your setup.

---

## 1. Required Tools & Hardware Modification

* **Dial Indicator (Analog or Digital)**
* **3D-Printed Toolhead Mount:** Print the [Creality K2 Plus Bed Leveling Adapter (Printables #1366545)](https://www.printables.com/model/1366545-creality-k2-plus-bett-nivellier-adapter) and mount your dial indicator securely onto the printhead.
* **Fluidd Web Interface:** Open Fluidd in your browser (`http://<K2-PLUS-IP>`) to enter exact X, Y, and Z coordinates under the **Toolhead** panel.

### ⚠️ Mandatory Clearance Modification (Nozzle Wiper Collision)
Before mounting the adapter or homing the printer, **trim/cut away a small notch at the rear right of the 3D-printed mount** (as shown in the photo below). Without this clearance cutout, the back of the adapter will collide with the K2 Plus rear nozzle wiper assembly during homing or rear-bed travel.

<img src="../images/dial-indicator-adapter-mod.jpg" width="420" alt="Trimmed rear clearance notch on the K2 Plus dial indicator adapter">

---

## 2. Thermal Stabilization (Heat Soak)

1. Set the bed temperature to **`60 °C`**.
2. Wait **at least 15 minutes** after reaching `60 °C` before starting any measurements.
   * *Why?* Large aluminum build plates expand and warp slightly while heating up. Measuring cold gives inaccurate results once the printer heats up for a real print.

---

## 3. Exact Screw Coordinates (Accounting for Probe Offset)

The dial indicator sits at a **Y-offset of `-20 mm`** relative to the nozzle, and the bed leveling screws are spaced **`360 mm` (X) × `280 mm` (Y)** apart. Use the following exact nozzle coordinates in Fluidd so the dial indicator plunger lands directly above each leveling screw:

| Corner Position | Fluidd / G-Code Coordinates | Travel Order |
| :--- | :--- | :---: |
| **Front-Left (FL / LO)** | `X44 Y52` | **1 (Reference `0.00 mm`)** |
| **Back-Left (BL / LB)** | `X44 Y339` | **2** |
| **Back-Right (BR / RB)** | `X306 Y339` | **3** |
| **Front-Right (FR / RO)** | `X306 Y52` | **4** |

---

## 4. Method A: Manual Step-by-Step Tramming (Clockwise)

> **⚠️ Safety Rule:** Never move the toolhead in X or Y while the dial indicator tip is touching the build plate. Always raise the bed/nozzle clearance in Z before traveling to the next corner.

1. **Home the Printer:** Click **Home All** in Fluidd and lower the bed to a safe starting clearance (e.g., `Z = 25 mm`).
2. **Set the Zero Reference (Front-Left):**
   * Move to **Front-Left (`X44 Y52`)**.
   * Lower Z by **`25 mm`** (to your measurement Z-height) so the dial indicator plunger touches the build plate with slight preload.
   * Rotate the bezel (or press *Zero*) on your dial indicator so the scale reads **`0.00 mm`**.
3. **Measure & Adjust Clockwise:**
   * Raise Z by **`20 mm`** to clear the build plate safely.
   * Move clockwise to the next corner (**Back-Left `X44 Y339` → Back-Right `X306 Y339` → Front-Right `X306 Y52`**).
   * At each corner, lower Z by **`20–25 mm`** back to the exact same measurement Z-height.
   * Adjust the bed leveling wheel underneath that corner until the dial indicator reads **`0.00 mm`**.
   * Raise Z by **`20 mm`** before moving to the next corner.
4. **Repeat Until Converged:**
   * Because adjusting one corner slightly tilts the opposite corner, repeat the clockwise loop (**FL → BL → BR → FR**) **2 to 3 times** until all four corners read **`0.00 mm`** (within `±0.02 mm`) without further adjustments.

---

## 5. Method B: Optional Klipper Macro (`BED_TRAM_DIAL`)

To automate the clockwise movements in Fluidd, add the macro below to your `printer.cfg` (or include it via a separate `macros.cfg` file, also saved in [`macros/bed_tram_dial.cfg`](../macros/bed_tram_dial.cfg)).

> **⚠️ Important Notes Before Using:**
> * **Verify Plunger Preload First:** Because dial indicators vary in plunger length, check manually at `X44 Y52` which `Z` height (`MEAS_Z`) gives comfortable preload on your specific indicator before running the macro for the first time, and adjust `MEAS_Z` and `SAFE_Z` if needed.
> * **Firmware Updates:** Official Creality K2 Plus firmware updates overwrite `printer.cfg`. Always keep a backup of this macro so you can easily restore it after an update.

```ini
[gcode_macro BED_TRAM_DIAL]
description: Semi-automated bed tramming with dial indicator (FL -> BL -> BR -> FR)
gcode:
    {% set SAFE_Z = 25.0 %}
    {% set MEAS_Z = 5.0 %}
    {% set SPEED = 6000 %}

    M117 Heating bed to 60C...
    M190 S60                       ; Heat bed to 60C (heat soak 15 min manually first)
    G28                            ; Home all axes
    G90                            ; Absolute positioning
    G1 Z{SAFE_Z} F1200             ; Move bed to safe travel clearance

    ; --- 1. Front-Left (Reference 0.00 mm) ---
    G1 X44 Y52 F{SPEED}
    G1 Z{MEAS_Z} F600
    M117 FL: Zero dial indicator, then click RESUME
    PAUSE

    ; --- 2. Back-Left ---
    G1 Z{SAFE_Z} F1200
    G1 X44 Y339 F{SPEED}
    G1 Z{MEAS_Z} F600
    M117 BL: Adjust screw to 0.00, then click RESUME
    PAUSE

    ; --- 3. Back-Right ---
    G1 Z{SAFE_Z} F1200
    G1 X306 Y339 F{SPEED}
    G1 Z{MEAS_Z} F600
    M117 BR: Adjust screw to 0.00, then click RESUME
    PAUSE

    ; --- 4. Front-Right ---
    G1 Z{SAFE_Z} F1200
    G1 X306 Y52 F{SPEED}
    G1 Z{MEAS_Z} F600
    M117 FR: Adjust screw to 0.00, then click RESUME
    PAUSE

    ; --- Finish safely ---
    G1 Z{SAFE_Z} F1200
    G1 X175 Y175 F{SPEED}
    M117 Tramming pass complete! Remove dial indicator.
```

---

## 6. Post-Tramming Verification

1. **Remove the Dial Indicator Adapter** from the toolhead.
2. **Run Auto Bed Leveling:** On the K2 Plus touchscreen, go to `Settings > Detecting options` and run a fresh **Auto Leveling** mesh so the printer records the newly trammed surface.
3. **First-Layer Test Squares:**
   * Slice and print five **`20 × 20 × 0.2 mm`** squares (one in each corner + one in the center).
   * Inspect the bottom of each square: all extrusion lines must be cleanly fused together and stay intact when scratched firmly with a fingernail.
