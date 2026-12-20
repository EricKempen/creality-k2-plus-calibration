# Input Shaping Analysis & High-Flow Speed/Quality Tuning (Creality K2 Plus)

Upgrading to the **Genuine E3D ObXidian™ High Flow 0.4 mm** nozzle increases volumetric flow capacity to **`35+ mm³/s`** (up from `~23 mm³/s`), while slightly changing the moving mass of the toolhead. To unlock higher print speeds without introducing ringing (*ghosting*) or visible Z-seams, acceleration and quality settings must be matched to the printer's **Input Shaping** results.

---

## 1. Input Shaping Analysis (`printer.cfg`)

After installing the E3D ObXidian nozzle assembly and running **Input Shaping** (`Settings > Detecting options`), the K2 Plus records the following resonance values at the bottom of `printer.cfg` (accessible via Fluidd under `Configuration > printer.cfg`):

```ini
#*# [input_shaper]
#*# shaper_type_x = ei
#*# shaper_freq_x = 58.0
#*# shaper_type_y = mzv
#*# shaper_freq_y = 42.6
```

### What These Numbers Mean
* **X-Axis (`58.0 Hz` — `EI` shaper):** High resonant frequency (`58 Hz`) indicating good X-gantry belt tension, with `EI` selected to suppress minor broadband toolhead vibrations. Safe max acceleration without ringing: **`6,000 – 7,500 mm/s²`**.
* **Y-Axis (`42.6 Hz` — `MZV` shaper):** Clean single-peak resonance (`42.6 Hz`), supporting crisp corners up to **`~5,300 mm/s²`**.
* **Practical Rule:** Because the Y-axis carries the heavier gantry mass, **keep Outer Wall acceleration at `4,500 mm/s²`** to eliminate ghosting while letting infill and travel moves accelerate much faster.

---

## 2. Optimized Process Settings (`0.20mm HighFlow @K2Plus ObXidian 0.4`)

Exported preset bundle available in [`profiles/`](../profiles/).

### Speeds (`Speed` Tab)

| Feature | Standard K2 Profile | High-Flow ObXidian 0.4 mm | Benefit |
| :--- | :---: | :---: | :--- |
| **First Layer** | `50 mm/s` | **`50 mm/s`** | Reliable bed adhesion |
| **First Layer Infill** | `105 mm/s` | **`105 mm/s`** | Clean, solid bottom layer |
| **Outer Wall** | `200 mm/s` | **`180 mm/s`** | Consistent gloss & sharp corners |
| **Inner Wall** | `300 mm/s` | **`300 mm/s`** | Fast perimeter support |
| **Sparse Infill** | `270 mm/s` | **`420 mm/s`** | Utilizes `35 mm³/s` high-flow capacity |
| **Internal Solid Infill** | `250 mm/s` | **`320 mm/s`** | Faster top/bottom build-up |
| **Top Surface** | `200 mm/s` | **`150 mm/s`** | Smooth, streak-free top finish |
| **Gap Infill** | `250 mm/s` | **`200 mm/s`** | Reduces vibration on narrow fills |

### Acceleration (`Speed > Acceleration`)

| Feature | Standard K2 Profile | High-Flow ObXidian 0.4 mm | Reason |
| :--- | :---: | :---: | :--- |
| **Normal Printing** | `6,000 mm/s²` | **`10,000 mm/s²`** | Faster overall internal moves |
| **Outer Wall** | `5,000 mm/s²` | **`4,500 mm/s²`** | Stays safely below Y-axis `5,300 mm/s²` limit |
| **Inner Wall** | `5,000 mm/s²` | **`7,000 mm/s²`** | Fast transition without affecting outer skin |
| **Top Surface** | `5,000 mm/s²` | **`4,000 mm/s²`** | Prevents micro-ripples on visible top layers |
| **Sparse Infill** | `5,000 mm/s²` | **`12,000 mm/s²`** | Major print-time reduction on large models |
| **Internal Solid Infill** | `5,000 mm/s²` | **`8,000 mm/s²`** | Rapid solid layer fill |
| **Travel** | `6,000 mm/s²` | **`15,000 mm/s²`** | Snappy non-print moves; reduces oozing |

### Quality & Seam Settings (`Quality` Tab)
* **Wall Generator:** **`Arachne`** (dynamically adjusts extrusion width for fine text and thin walls).
* **Seam Position:** **`Aligned`** + **Scarf Joint Seam:** **`Contour`** (blends seam start/end smoothly on curved walls).
* **Wall Printing Order:** **`Inner/Outer`** (best overhang support and dimensional accuracy).
* **Overhangs:** **`Detect overhang wall`** enabled (`ON`) for automatic speed reduction and fan boost on steep angles.
