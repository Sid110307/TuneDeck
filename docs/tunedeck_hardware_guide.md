<!-- title: TuneDeck Hardware Guide -->

# TuneDeck — Hardware Guide

Part 1 of the TuneDeck build: everything needed to design, order, assemble, and bring up the mainboard. The sync daemon, player UI, and enclosure/CAD each get their own follow-up guide — this one stops at "board powers on, DAC makes noise, buttons register." That's the right place to stop, because nothing in the firmware depends on hardware you haven't verified yet.

Your KiCad project already exists at `pcb/TuneDeck.kicad_pro` with an empty schematic — this guide fills it in, block by block.

---

## 1. Design approach

One design, raw ICs throughout — no breakout-module fallbacks. PCM5102A, TLE2426, NE5532, and IP5306 are all placed and soldered directly on the mainboard. Fab and assembly is a separate, later decision (§8: Lion Circuits Peenya as the primary turnkey option, JLCPCB as a fast-prototype fallback) — it doesn't change anything about the schematic or BOM in this guide, since both houses are working from the same gerbers and BOM either way.

---

## 2. System architecture

```mermaid
flowchart TB
    subgraph power["Power"]
        USBC[USB-C In]
        IP5306[IP5306\nCharge + Boost]
        BATT[(1S LiPo\n2000 mAh)]
        LDO[3.3V LDO\nanalog rail]
    end

    subgraph compute["Compute"]
        PI[Raspberry Pi Zero 2 W]
    end

    subgraph audio["Audio"]
        DAC[PCM5102A\nI2S DAC]
        AMP[NE5532 + TLE2426\nHeadphone Amp]
        JACK[3.5mm Jack]
    end

    subgraph io["Display & Controls"]
        LCD[ST7789 2.0in SPI LCD]
        BTNS[7x Tactile Buttons]
        PWR[Power Button]
    end

    STORAGE[(microSD\n128GB)]

    USBC --> IP5306
    BATT <--> IP5306
    IP5306 -->|5V| PI
    IP5306 -->|5V| LDO
    LDO -->|3.3V analog| DAC

    PI -->|I2S| DAC
    DAC -->|analog L/R| AMP
    AMP --> JACK

    PI -->|SPI| LCD
    PI -->|GPIO| BTNS
    PI -->|GPIO wake| PWR
    PI --- STORAGE
```

Two rules this design holds to throughout:

- **Playback never depends on sync.** The Pi reads local files off the SD card through mpv/ALSA; Spotify, Wi-Fi, and the sync daemon are a separate concern layered on top in the software guide.
- **Audio gets its own clean 3.3V rail.** The Pi's onboard 3.3V regulator is shared with everything digital on the board (SPI, GPIO pull-ups, Wi-Fi). Feeding the DAC from that same rail invites switching noise into the analog path, so a dedicated LDO sources the DAC's analog supply straight off the 5V rail instead.

---

## 3. Bill of materials

Prices are rough per-unit estimates at qty 1–5, for orientation only — check current pricing when you order.

### 3.1 Compute & storage

| Part | Package | Qty | Notes |
|---|---|---|---|
| Raspberry Pi Zero 2 W (no header) | — | 1 | Buy the header-less version; you'll solder a 2×20 male header yourself so it plugs into the carrier board's female socket |
| 2×20 pin male header, 2.54mm, low-profile | THT | 1 | Solder to the Pi |
| 2×20 pin female header socket, 2.54mm, 8.5mm stack height | THT | 1 | On the TuneDeck mainboard |
| microSD card, 128GB, UHS-I A1/A2 | — | 1 | ~20,000 songs at 160kbps Opus |

### 3.2 Power

| Part | Package | Qty | Notes |
|---|---|---|---|
| IP5306 | SOP-8 | 1 | Charge management + 5V boost + power-key logic, the chip inside most cheap power banks |
| Shielded power inductor, 2.2µH, ≥2A saturation | SMD (e.g. 4×4mm) | 1 | Boost converter inductor for IP5306 |
| USB-C receptacle, power-only (CC1/CC2 via 5.1kΩ to GND) | SMD, 6-pin or 16-pin | 1 | e.g. Hroparts TYPE-C-31-M-12 or equivalent — no PD controller needed, we only want 5V |
| 1S LiPo battery, 2000mAh, JST-PH 2-pin | — | 1 | Flat pack, ~60×40×6mm class |
| JST-PH 2-pin SMD connector | SMD | 1 | Mates with battery lead |
| MCP1700-3302E or AMS1117-3.3 | SOT-23 / SOT-223 | 1 | Dedicated analog 3.3V LDO, fed from IP5306's 5V rail, powers only the DAC |
| Schottky diode, 1A (e.g. SS14) | SOD-123 | 1 | Reverse-current protection per IP5306 reference design |
| Tactile switch, 6×6mm | SMD | 1 | IP5306 KEY pin — this is the physical power button |
| Ceramic caps: 10µF, 1µF, 100nF (several of each) | 0603/0805 | ~10 | Decoupling for IP5306, LDO, DAC |
| Resistors: 5.1kΩ ×2, 10kΩ ×4, misc | 0603 | ~10 | CC lines, pull-ups, charge/voltage-set per datasheet |

### 3.3 Audio

| Part | Package | Qty | Notes |
|---|---|---|---|
| PCM5102A | TSSOP-20 | 1 | Raw IC, placed directly — pin names in §5.3 are what you'll wire in KiCad |
| NE5532 | SOIC-8 | 1 | Dual op-amp, one channel each for L/R headphone drive |
| TLE2426 | SOIC-8 | 1 | Rail-splitter — creates a virtual ground at Vcc/2 for single-supply op-amp biasing (classic "CMoy" topology) |
| 3.5mm TRS headphone jack, PCB-mount, with switch contact | THT | 1 | Switch contact wired to a GPIO for auto-pause on unplug |
| Resistors: 47Ω ×2 (output series), 10kΩ ×6 (summing/bias), 1kΩ ×2 (gain-set) | 0603 | ~10 | |
| Capacitors: 2.2µF film or tantalum ×4 (AC coupling), 100nF ×4 (decoupling), 47µF ×1 (rail-splitter reservoir) | 0603/0805/tantalum | ~10 | |

### 3.4 Display

| Part | Package | Qty | Notes |
|---|---|---|---|
| 2.0" IPS SPI display module, ST7789, 240×320, 8-pin (VCC/GND/SCL/SDA/RES/DC/CS/BLK) | module | 1 | Buy as a pre-made breakout — nobody hand-places the raw driver IC |
| 2.54mm 8-pin header/socket | THT | 1 | Connects the display module to the mainboard |

### 3.5 Controls

| Part | Package | Qty | Notes |
|---|---|---|---|
| Tactile switch, low-profile SMD | SMD | 7 | Up, Down, Left, Right, Select, Back, Play/Pause |
| Slide switch (hold/lock) | THT/SMD | 1 | Optional — disables buttons in a pocket |
| LED, 0603, any color | SMD | 1 | Status indicator |
| Resistor, 330Ω | 0603 | 1 | LED current-limit |
| Resistors, 10kΩ | 0603 | ~9 | Button pull-ups (or use the Pi's internal pull-ups and skip these — see §5.4, "on button pull-ups") |

### 3.6 PCB & fasteners

| Part | Notes |
|---|---|
| 2-layer PCB, ~65×95mm, 1.6mm, black soldermask | Standard 2-layer service at either fab house (§8) |
| M2 brass heat-set inserts ×4 | For the enclosure, not this board — listed here for the combined order |

---

## 4. Full pin & signal map

Every GPIO this design uses on the Pi Zero 2 W's 40-pin header, so nothing collides once you start wiring in KiCad.

| Signal | BCM GPIO | Header pin | Connects to |
|---|---|---|---|
| 5V in | — | 2 or 4 | IP5306 VOUT |
| GND | — | 6, 9, 14, 20, 25, 30, 34, 39 | Common ground |
| I2S BCLK | GPIO18 | 12 | PCM5102A BCK |
| I2S LRCLK | GPIO19 | 35 | PCM5102A LRCK |
| I2S DOUT | GPIO21 | 40 | PCM5102A DIN |
| DAC mute (XSMT) | GPIO22 | 15 | PCM5102A XSMT — drive high after boot to avoid a pop |
| SPI MOSI | GPIO10 | 19 | Display SDA |
| SPI SCLK | GPIO11 | 23 | Display SCL |
| SPI CE0 | GPIO8 | 24 | Display CS |
| Display DC | GPIO25 | 22 | Display DC |
| Display RESET | GPIO24 | 18 | Display RES |
| Display backlight (PWM0) | GPIO12 | 32 | Display BLK, via transistor — see §5.4 step 2 |
| Button: Up | GPIO5 | 29 | Switch to GND |
| Button: Down | GPIO6 | 31 | Switch to GND |
| Button: Left | GPIO16 | 36 | Switch to GND |
| Button: Right | GPIO20 | 38 | Switch to GND |
| Button: Select/OK | GPIO26 | 37 | Switch to GND |
| Button: Back | GPIO13 | 33 | Switch to GND |
| Button: Play/Pause | GPIO23 | 16 | Switch to GND |
| Headphone detect | GPIO27 | 13 | Jack switch contact to GND |
| Power wake | GPIO3 | 5 | See §5.4, "power button / wake behavior" |
| Status LED | GPIO4 | 7 | Via 330Ω to LED anode |

That's 20 of the Zero 2 W's 26 usable GPIOs, none of them double-booked. GPIO20 is technically also the I2S data-input pin (`PCM_DIN`) — unused here since TuneDeck never records audio, so it's free to reuse for the Right button.

---

## 5. Schematic capture — full build order

Build these as separate hierarchical sheets in KiCad (`Place → Add Sheet`) — `pi_connector.kicad_sch`, `power.kicad_sch`, `audio.kicad_sch`, `display_controls.kicad_sch` — in that order. Each depends on net names the previous one defines, so building them in this sequence means you're never wiring a sheet to a net that doesn't exist yet.

Every step below tells you exactly what to place and exactly what net or pin to wire it to. Net names in backticks are the labels you'll actually type into KiCad's net label tool — reuse the same spelling on every sheet that needs it.

A note on IC pin numbers: the connections below are given by **pin name**, not physical pin number. That's deliberate — a schematic symbol is logical, and physical pin numbering only matters once you assign a footprint. For the two hand-drawn symbols (IP5306, TLE2426) confirm the name-to-pin-number mapping against the current datasheet before you assign footprints in §6 step 5; for NE5532 the pinout below is the industry-standard 8-pin dual-op-amp layout and you can take it as given.

### 5.1 Sheet 1 — `pi_connector.kicad_sch`

1. Place one 2×20 female pin socket symbol (footprint later: `Connector_PinSocket_2.54mm:PinSocket_2x20_P2.54mm_Vertical`).
2. Label every pin with the net name from the §4 table — `5V` (pin 2 or 4), `GND` (all ground pins), `I2S_BCLK` (12), `I2S_LRCLK` (35), `I2S_DOUT` (40), `DAC_XSMT` (15), `SPI_MOSI` (19), `SPI_SCLK` (23), `SPI_CE0` (24), `DISP_DC` (22), `DISP_RES` (18), `DISP_BL_CTRL` (32), `BTN_UP` (29), `BTN_DOWN` (31), `BTN_LEFT` (36), `BTN_RIGHT` (38), `BTN_SEL` (37), `BTN_BACK` (33), `BTN_PLAY` (16), `HP_DETECT` (13), `PWR_WAKE` (5), `LED_CTRL` (7).
3. Also label pin 1 or 17 as `3V3` — this is the Pi's own digital 3.3V rail, used later for the display and pull-ups. Do not reuse this label for anything analog.

This sheet is now the master net-name reference. Every other sheet just wires to these same labels — you won't draw a single wire back to this sheet.

### 5.2 Sheet 2 — `power.kicad_sch`

```mermaid
flowchart LR
    USBC[USB-C\nVBUS] -->|5V, charging| IP5306
    BATT[1S LiPo] <-->|charge/discharge| IP5306
    KEY[Power button] --> IP5306
    IP5306 -->|VOUT| SYS[5V]
    SYS --> LDO[3.3V LDO]
    LDO --> DACRAIL[3V3_ANALOG]
```

1. Place the USB-C receptacle. Tie both VBUS pins together to net `VBUS_5V`. Tie both GND pins together to `GND`. Add two 5.1kΩ resistors from CC1 and CC2 each to `GND` — this is what tells any USB-C source "I just want 5V, no PD negotiation."
2. Place the Schottky diode (SS14 or similar). Anode → `VBUS_5V`. Cathode → new net `VIN_IP5306`. This blocks backfeed into the USB-C port when running off battery.
3. Draw the IP5306 symbol with six named pins: `VIN`, `VOUT`, `BAT`, `GND`, `KEY`, `LX`.
   - `VIN` → `VIN_IP5306`. Add a 10µF + 100nF decoupling pair from this pin to `GND`, placed close to the symbol.
   - `GND` → `GND`.
4. Place the JST-PH 2-pin battery connector. Pin 1 (+) → new net `BAT`. Pin 2 (–) → `GND`.
5. Wire `BAT` → IP5306 `BAT` pin. Add another 10µF + 100nF decoupling pair on this net.
6. Place the 2.2µH shielded inductor. One end → IP5306 `LX` pin. Other end → new net `5V`.
7. Wire IP5306 `VOUT` pin → `5V`. Add a 10µF + 100nF decoupling pair on `5V`.
8. Place the 6×6mm tactile switch. One leg → IP5306 `KEY` pin. Other leg → `GND`.
9. Add whatever ISET/VSET (or equivalent) resistor network your specific IP5306 datasheet revision calls for, targeting ~1A charge current and 5.0V boost output — the exact pin names and resistor values vary slightly by datasheet revision, so pull up the current PDF for this one step rather than trusting a value from memory.
10. Place the LDO (MCP1700-3302E or AMS1117-3.3). `IN` → `5V`. `GND`/`COM` → `GND`. `OUT` → new net `3V3_ANALOG`. Add a 1µF input cap and 10µF output cap per the LDO's own datasheet.
11. Confirm at this point that `5V` connects back to the Pi connector sheet's `5V` label (pin 2/4) and that `3V3_ANALOG` does **not** touch the `3V3` label from sheet 1 anywhere. That separation is the entire reason the LDO exists.

### 5.3 Sheet 3 — `audio.kicad_sch`

**DAC — PCM5102A**, named pins `DIN`, `BCK`, `LRCK`, `SCK`, `FMT`, `FLT`, `DEMP`, `XSMT`, `AVDD`, `DVDD`, `AGND`, `DGND`, `OUTL+`, `OUTL-`, `OUTR+`, `OUTR-`:

1. `BCK` → `I2S_BCLK`. `LRCK` → `I2S_LRCLK`. `DIN` → `I2S_DOUT`.
2. `SCK` → `GND` (auto-clock mode, no external oscillator needed). `FMT` → `GND` (I2S format). `FLT` → `GND` (normal filter). `DEMP` → `GND` (de-emphasis off).
3. `XSMT` → `DAC_XSMT`, plus a 10kΩ pull-up from `XSMT` to `3V3_ANALOG` so the DAC defaults to muted if the Pi hasn't booted yet.
4. `AVDD` and `DVDD` → `3V3_ANALOG`, each with its own 1µF + 100nF decoupling pair to `GND`.
5. `AGND` and `DGND` → `GND`.
6. Differential-to-single-ended summing: `OUTL+` through a 10kΩ resistor and `OUTL-` through a 10kΩ resistor, both landing on a shared node — call it `AUD_L`. Same pattern for `OUTR+`/`OUTR-` → `AUD_R`.
7. `AUD_L` → 2.2µF coupling cap → new net `AUD_L_AC`. `AUD_R` → 2.2µF coupling cap → new net `AUD_R_AC`.

**Headphone amp — TLE2426 + NE5532, CMoy topology:**

8. Place the TLE2426. `IN` → `5V`. `COM` → `GND`. `OUT` → new net `VGND`. Add a 47µF cap from `VGND` to `GND` right at the pin.
9. Place the NE5532, standard dual-op-amp pinout: pin1 `OUT1`, pin2 `IN1-`, pin3 `IN1+`, pin4 `V-`, pin5 `IN2+`, pin6 `IN2-`, pin7 `OUT2`, pin8 `V+`.
10. `V+` (pin8) → `5V`. `V-` (pin4) → `GND`.
11. Left channel: `IN1+` (pin3) → `AUD_L_AC` through a 10kΩ input resistor, with that same node also biased to `VGND` per the standard single-supply bias network. Feedback: 10kΩ from `OUT1` (pin1) to `IN1-` (pin2), and 1kΩ from `IN1-` to `VGND` — sets roughly 11x gain.
12. Right channel: mirror step 11 on `IN2+`/`IN2-`/`OUT2` (pins 5/6/7), fed from `AUD_R_AC`.
13. From `OUT1` and `OUT2`: each through a 47Ω series resistor, then a 2.2µF AC-coupling cap, to the headphone jack's tip and ring respectively. Jack sleeve → `GND`.
14. Jack switch contact → `HP_DETECT` (already defined on sheet 1), with a 10kΩ pull-up to `3V3`.

If 11x gain turns out uncomfortably loud on sensitive IEMs once you're testing, drop the 10kΩ feedback resistor to something like 4.7kΩ — that's a value swap, not a topology change.

### 5.4 Sheet 4 — `display_controls.kicad_sch`

1. Place the 8-pin display header: `VCC`, `GND`, `SCL`, `SDA`, `RES`, `DC`, `CS`, `BLK`.
   - `VCC` → `3V3` (the Pi's digital rail — LCD switching noise belongs nowhere near `3V3_ANALOG`).
   - `GND` → `GND`. `SCL` → `SPI_SCLK`. `SDA` → `SPI_MOSI`. `CS` → `SPI_CE0`. `DC` → `DISP_DC`. `RES` → `DISP_RES`.
2. Place a logic-level N-channel MOSFET (or NPN transistor) for backlight switching. Gate/base → `DISP_BL_CTRL` (through a 1kΩ base resistor if using a BJT). Source/emitter → `GND`. Drain/collector → the display header's `BLK` pin. `BLK` never ties directly to `3V3`.
3. Place the 7 tactile switches — Up, Down, Left, Right, Select, Back, Play/Pause. Each: one leg → its net (`BTN_UP` … `BTN_PLAY`), other leg → `GND`. Pull-ups are handled in software by default — see the note below before deciding whether to also populate resistor footprints here.
4. Optional: place the hold/lock slide switch in series with the shared `GND` return of all 7 buttons, so a single switch disables the whole cluster at once.
5. Place the status LED and its 330Ω resistor: `LED_CTRL` → 330Ω → LED anode; LED cathode → `GND`.

**On button pull-ups:** enable the Pi's internal pull-ups in software (`pull_up_down=GPIO.PUD_UP` or the `libgpiod` equivalent) rather than populating 9 discrete resistor footprints — one less thing to place and route, and it works fine at this scale. If you'd rather have deterministic hardware pull-ups, add 10kΩ from each button net to `3V3` in step 3 instead; either is valid, just decide before you finalize footprints since it changes what's on the board.

**On contact bounce:** if you notice it during bring-up on the buttons you'll mash hardest (Play/Pause, navigation), a 100nF cap across the switch fixes it. Cheap to add later — leave those footprints unpopulated (DNP) on the first spin rather than guessing you'll need them.

**On power button / wake behavior:** the IP5306 `KEY` switch from §5.2 is the hard on/off — it controls whether the boost converter outputs 5V at all. Software sleep is a separate mechanism: pulling GPIO3 (`PWR_WAKE`) low while the Pi is halted wakes it back up, the same trick most Pi power-button HATs use. Get the board working with just the hard `KEY` button first; wiring a diode-OR so one physical button drives both `KEY` and `PWR_WAKE` is a refinement for after bring-up, not a layout blocker.

---

## 6. KiCad workflow

Your project already has `TuneDeck.kicad_pro`, an empty `TuneDeck.kicad_sch`, and an empty `TuneDeck.kicad_pcb`. Here's the path from that starting point to gerbers.

1. **Set up hierarchical sheets.** Open the root schematic, `Place → Add Sheet`, create the four sheets in the order used in §5: `pi_connector`, `power`, `audio`, `display_controls`. Each gets its own `.kicad_sch` file automatically.
2. **Place symbols per sheet, following §5's step-by-step order.** Search the built-in libraries for generic passives (R, C, D, LED) and connectors. For the ICs without built-in symbols (IP5306, PCM5102A, TLE2426), either find a community library (search KiCad's official third-party library list or SnapEDA/Ultra Librarian for the exact part) or draw a simple rectangular symbol yourself with pins per the datasheet — for a first board, don't spend more than 10 minutes per symbol; a plain box with correctly labeled pins is enough.
3. **Wire nets and label them.** Use net labels (`Place → Add Net Label`) matching the exact net names used throughout §5 (`I2S_BCLK`, `SPI_MOSI`, `5V`, `3V3_ANALOG`, etc.) rather than drawing wires across sheet boundaries — this is what makes multi-sheet schematics manageable.
4. **Run ERC** (`Inspect → Electrical Rules Checker`) and clear every warning before moving to layout. Pay particular attention to unconnected pins on the IC symbols you hand-drew.
5. **Assign footprints** (`Tools → Assign Footprints`). Match each symbol to the package column in the BOM tables above (e.g., PCM5102A → `Package_SO:TSSOP-20_4.4x6.5mm_P0.65mm`).
6. **Generate a netlist / update PCB** (`Tools → Update PCB from Schematic`, F8). This pulls every footprint into `TuneDeck.kicad_pcb` as an unplaced ratsnest.
7. **Set the board outline** on the Edge.Cuts layer — see §7.1 for dimensions — before placing anything else.
8. **Place footprints, then route** — see §7 for the placement zones and rules.
9. **Run DRC** (`Inspect → Design Rules Checker`) until clean.
10. **Generate fabrication outputs**: `File → Fabrication Outputs → Gerbers` and `→ Drill Files`, plus `File → Fabrication Outputs → Component Placement (.pos) File` and a BOM export (`Tools → Generate BOM` or the built-in BOM exporter) — you'll want the CPL and BOM regardless of which house does assembly.

---

## 7. PCB layout

### 7.1 Board outline

Target roughly **65mm × 95mm**, which fits the Pi Zero 2 W (65×30mm) along one edge with room below for the battery, display, and button cluster — iPod-classic territory, matching the enclosure target in the project brief. Draw this as a rectangle (or rounded-rectangle, KiCad supports arcs on Edge.Cuts) on the Edge.Cuts layer before placing parts, not after.

### 7.2 Placement zones

```mermaid
flowchart TB
    subgraph board["Board, top view"]
        direction TB
        A["Pi Zero 2 W header + antenna keepout\n(top edge — keep this end clear of copper/metal)"]
        B["Display connector + buttons\n(center — pokes through the front enclosure)"]
        C["Audio section: DAC, LDO, headphone amp\n(one side, away from Wi-Fi antenna and SPI clock)"]
        D["Power section: IP5306, inductor, USB-C, battery connector\n(bottom edge — external connectors live here)"]
        A --- B --- C
        B --- D
    end
```

- **Wi-Fi antenna keepout**: the Pi Zero 2 W's antenna sits at one end of the board. Keep copper pour, the battery, ground plane, screws, and the metal shell of the headphone jack away from that end — treat it as a hard exclusion zone roughly 15mm deep across the antenna's width. Crowding it is the single most common way to quietly wreck Wi-Fi range on a Pi HAT design.
- **Audio isolation**: keep the DAC, LDO, and headphone amp physically apart from the boost converter's inductor/switching node (LX) and from the SPI clock line. Don't route SPI_SCLK parallel and adjacent to the analog output traces for any real distance.
- **Connectors on the edge**: USB-C and the headphone jack both need to reach the enclosure's exterior — place them on the same board edge that lines up with the enclosure's bottom face.

### 7.3 Stackup

**2-layer is the right call for V1.** It's dramatically cheaper (a handful of dollars for 5 boards vs. ~$50+ for 4-layer) and, with the isolation practices above, perfectly adequate for this signal mix — nothing here is high-speed enough to need buried planes. Pour ground on both layers, stitch them with vias every ~10-15mm and especially around the antenna keepout and along the audio section's border, and treat the top-layer pour as the primary return path under the I2S and SPI traces.

If you later want a quieter noise floor, a 4-layer upgrade (signal/GND/PWR/signal) is a drop-in revision — don't let it block getting V1 built and tested.

### 7.4 Routing rules

- Route I2S and SPI signals as a group, roughly matched in length to each other, without worrying about impedance control — these are low-speed digital signals well within a 2-layer board's comfort zone.
- Keep the boost converter's LX-to-inductor-to-VOUT loop as small and short as possible; this is the noisiest node on the board.
- Widen the 5V and GND traces feeding the Pi to at least 0.5mm (20mil) — the Zero 2 W under Wi-Fi TX load can pull several hundred mA in bursts.
- Route the differential DAC outputs (OUTL+/-, OUTR+/-) as tightly-coupled pairs into the summing resistors.

### 7.5 DFM checklist before ordering

- [ ] DRC clean, zero unrouted nets
- [ ] Board outline is a single closed loop on Edge.Cuts
- [ ] Silkscreen doesn't overlap pads (most fabs clip it automatically, but check anyway)
- [ ] Mounting holes for M2 heat-set inserts placed and clear of components underneath
- [ ] Minimum trace/space at or above 5mil/5mil — comfortably within standard-tier capability at any house (Lion Circuits, JLCPCB, etc.), no need to request an advanced tier for this design
- [ ] Fiducials added for machine assembly — 2–3, standard placement, needed regardless of which house runs PCBA
- [ ] Footprint polarity double-checked on the diode, LEDs, and any polarized caps — this is the #1 cause of a dead-on-arrival board

---

## 8. Manufacturing & ordering

**Primary: Lion Circuits, Peenya** — turnkey fab + PCBA with a western-leaning component supply chain, which matters for parts like the IP5306 and TLE2426 where sourcing consistency is worth more than shaving a dollar off the BOM.

1. Export gerbers, drill files, the `.pos` placement file, and BOM per §6 step 10.
2. Send the gerber package for the bare board plus BOM + CPL for assembly through Lion Circuits' turnkey flow — confirm their specific file-format and BOM-column requirements before submitting, since they differ in details from JLCPCB's (don't assume JLCPCB's upload format transfers 1:1).
3. Flag any part not in their standard sourcing (likely candidates: the exact USB-C receptacle, the shielded inductor) for consigned/customer-supplied sourcing if their turnkey library doesn't carry it.
4. Review the placement preview before confirming — this is where a flipped footprint gets caught before it's soldered down.
5. Order the tall through-hole parts (headers, the display connector, jacks, switches, battery connector) separately and hand-solder those after the assembled board arrives — turnkey PCBA runs rarely place tall THT parts economically at low quantity.

**Fallback: JLCPCB** — if you want a faster prototype turn on a spin (their SMT assembly library conveniently already covers IP5306, PCM5102A, NE5532, and TLE2426 as commonly-stocked parts) before committing a larger run to Lion Circuits. Same gerbers, BOM, and CPL files work for either — this is purely a "who do I send the same files to" decision, not a design fork.

Budget roughly **$35–55** for one complete assembled board, separate from the Pi, display module, battery, and microSD.

---

## 9. Bring-up & test procedure

Do this in order — every step is there to catch one specific class of mistake before it can damage the next thing you connect.

1. **Before populating anything**, visually inspect the bare board against the schematic — check silkscreen reference designators line up with where you expect each part.
2. **Populate the power section only.** No Pi, no DAC, nothing else.
3. **Power up via USB-C, no battery yet.** Measure VOUT with a multimeter — expect ~5.0–5.1V. If it's absent or wrong, stop here; nothing downstream matters until this is right.
4. **Connect the battery**, confirm charging behavior (most IP5306 boards have a charge-status LED behavior you can observe, or measure BAT voltage rising over time).
5. **Test the KEY button**: short press should toggle VOUT on/off. Confirm with the multimeter.
6. **Populate the audio section.** Power up, measure `3V3_ANALOG` at the LDO output — should read 3.3V, independent of whether the Pi is connected.
7. **Populate display and control sections.**
8. **Plug in the Pi** (unpowered, i.e., board power off first), then power up.
9. **First boot**: flash Raspberry Pi OS Lite 64-bit to the microSD, enable SPI and I2S in `raspi-config` (or `/boot/firmware/config.txt` directly — add `dtparam=i2s=on` and load an I2S DAC overlay such as `dtoverlay=hifiberry-dac` as a starting point, since PCM5102A shares its pin-compatible wiring with several existing overlays), boot, and confirm the Pi enumerates over SSH or a console cable.
10. **Audio smoke test**: `speaker-test -c2` or `aplay` a known WAV file, confirm sound out of the headphone jack.
11. **Display smoke test**: run a minimal ST7789 driver example (e.g., via `luma.lcd` or a framebuffer test pattern) and confirm the panel lights up and draws correctly.
12. **Button smoke test**: read each GPIO with `libgpiod`'s `gpioget` while pressing each button, confirm each one pulls low independently with no cross-talk.

Anything failing at a given step means the problem is almost certainly in that step's section — you don't have to suspect the whole board.

---

## 10. Cost summary

| | Estimate |
|---|---|
| Bare PCB + assembly/parts (§8) | ~$45 |
| Raspberry Pi Zero 2 W | ~$18 |
| Display module | ~$8 |
| Battery (2000mAh 1S LiPo) | ~$8 |
| microSD 128GB | ~$12 |
| Misc (THT parts not in the assembly BOM: headers, jack, switches) | ~$10 |
| **Total, one unit** | **~$100** |

Enclosure (3D printing, fasteners) is a separate line item covered in the enclosure guide, typically another $5–10 in filament for a couple of print attempts.

---

## 11. What's next

With a bring-up-tested board in hand, the next two guides cover:

- **Software guide** — the sync daemon (spotDL/yt-dlp-based), the SQLite library schema, the mpv-backed player UI, and the systemd services that tie them together.
- **Enclosure guide** — the 3D-printed shell, button caps, display lens, and heat-set insert layout that this board's mounting holes and connector placement were designed around.

Ask for either when you're ready — the board design in this guide is the dependency both of them build on.
