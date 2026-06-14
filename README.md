# Beckhoff EL5021 Modification: 1 V<sub>pp</sub> / 11 µA<sub>pp</sub> / TTL Multi-Signal Input

The Beckhoff **EL5021** is a 1 V<sub>pp</sub> sine encoder input terminal that — with minor hardware modifications — can also accept **11 µA<sub>pp</sub>** current-loop signals (e.g. Heidenhain LS403 glass scales) and, according to the internal IC datasheet, also **TTL** differential signals.

This modification has been validated on real hardware:
- **1 V<sub>pp</sub>**: Baumer OG73 S SN1024 (SEW-branded) - tested ✅
- **11 µA<sub>pp</sub>**: Heidenhain LS403 glass scale - tested ✅
- **TTL**: supported per iC-NQI datasheet - untested 🔲

A video of the successfully modified EL5021 with a Heidenhain LS403 (11 µA<sub>pp</sub> signals) can be found [on YouTube](https://www.youtube.com/watch?v=7jDW5qufMvM).

The EL5021 uses an **iC-Haus iC-NQI** 13-bit signal conditioning interpolator internally. Beckhoff follows the reference frontend design from the iC-NQI datasheet closely, which makes the modification straightforward: **no I²C EEPROM reprogramming of the iC-NQI is required.**

> **Context:** This modification is part of a CNC retrofit of a Maho MH400E milling machine. Three modified EL5021 terminals are used to read 20 µm / 11 µA<sub>pp</sub> signals from Heidenhain LS403 linear scales, feeding a LinuxCNC/EtherCAT control system based on Beckhoff hardware and the IgH EtherCAT master with linuxcnc-ethercat (lcec).

> **Disclaimer:** This guide describes one possible approach to modifying the EL5021 and is provided for informational purposes only. Performing this modification will void the manufacturer's warranty. Any modifications are carried out entirely at your own risk. The author accepts no responsibility or liability for any damage to equipment, data loss, or any other consequences arising from following this guide.

---

## How it works

The iC-NQI frontend supports three input configurations through component selection. The EL5021 ships configured for 1 V<sub>pp</sub> only, with:
- Three **120 Ω termination resistors** (for 1 V<sub>pp</sub> differential line termination)
- Six **4.7 kΩ resistors** (signal conditioning network)

To support 11 µA<sub>pp</sub> current-loop signals (and TTL), the frontend must be reconfigured per the iC-NQI "Combined input circuit" (datasheet p. 24, Figure 30):

| Component | Original | Modified |
|-----------|----------|----------|
| 3× termination resistors | 120 Ω | **removed** |
| 6× signal resistors | 4.7 kΩ | **47 kΩ – 50 kΩ** (e.g. 49.9 kΩ) |

This matches the iC-Haus reference design for combined 11 µA / 1 V<sub>pp</sub> / TTL input:

![iC-NQI Combined Frontend Reference](modifications/Frontend_Combined_Suggestion.png)

*Figure 30 from the [iC-NQI datasheet](https://www.ichaus.de/product/ic-nqi/#documents) — combined input circuit for 11 µA, 1 V<sub>pp</sub> (with external 120 Ω) or TTL signals.*

The original EL5021 frontend layout:

![EL5021 Original Frontend Schematic](modifications/Frontend_EL5021.png)

---

## Required components

- Soldering iron with fine tip (hot air station recommended for 0603 SMD work)
- Tweezers, flux, solder wick
- **6× resistors** in the 47 kΩ – 50 kΩ range (e.g. 49.9 kΩ 1%), 0603 package, all 6 need to be identical
- *(The 120 Ω resistors are removed and not replaced)*

I used a [JBC DMPSE-2QC](https://www.jbctools.com/dmpse-complete-rework-station-product-1643.html) reworkstaion for my modifications.

> **Note:** If you still want to use 1 V<sub>pp</sub> encoders after the modification, the 120 Ω termination must be provided externally at the connector.

---

## Modification steps

### 1 — Open the terminal

> **Warning:** Opening the terminal will void any warranty. Proceed carefully; the PCB and housing clips are fragile.

<details>
<summary><strong>How to open the EL5021 housing</strong></summary>

The EL5021 housing is held together by plastic snap clips along both long sides. It can be opened without tools, but two flat-blade screwdrivers make it significantly easier and reduce the risk of damaging clips.

Recommended tools:

![Tools 1](opening_terminal/0_tools1.jpg)
![Tools 2](opening_terminal/0_tools2.jpg)

The terminal in its closed state:

![Closed terminal](opening_terminal/0.jpg)

Insert a flat screwdriver into the gap on one long side and gently pry the clip open. Work your way along both sides alternately — do not force one side fully open before releasing the other. The clip positions are visible as slight indentations along the housing edge.

Steps 1 – 27 show the full process:

| | | |
|---|---|---|
| ![Step 1](opening_terminal/1.jpg) | ![Step 2](opening_terminal/2.jpg) | ![Step 3](opening_terminal/3.jpg) |
| ![Step 4](opening_terminal/4.jpg) | ![Step 5](opening_terminal/5.jpg) | ![Step 6](opening_terminal/6.jpg) |
| ![Step 7](opening_terminal/7.jpg) | ![Step 8](opening_terminal/8.jpg) | ![Step 9](opening_terminal/9.jpg) |
| ![Step 10](opening_terminal/10.jpg) | ![Step 11](opening_terminal/11.jpg) | ![Step 12](opening_terminal/12.jpg) |
| ![Step 13](opening_terminal/13.jpg) | ![Step 14](opening_terminal/14.jpg) | ![Step 15](opening_terminal/15.jpg) |
| ![Step 16](opening_terminal/16.jpg) | ![Step 17](opening_terminal/17.jpg) | ![Step 18](opening_terminal/18.jpg) |
| ![Step 19](opening_terminal/19.jpg) | ![Step 20](opening_terminal/20.jpg) | ![Step 21](opening_terminal/21.jpg) |
| ![Step 22](opening_terminal/22.jpg) | ![Step 23](opening_terminal/23.jpg) | ![Step 24](opening_terminal/24.jpg) |
| ![Step 25](opening_terminal/25.jpg) | ![Step 26](opening_terminal/26.jpg) | ![Step 27](opening_terminal/27.jpg) |

</details>

---

### 2 — Remove the PCB and front connector assembly

<details>
<summary><strong>How to remove the PCB and front connector half</strong></summary>

After opening the housing, the PCB is retained by one half of the front connector block. This must be separated from the housing before the PCB can be lifted out.

The process is shown in the animation below and in images 100 – 114:

![Separating front connector](opening_terminal/separate_terminal.gif)

| | | |
|---|---|---|
| ![Step 100](opening_terminal/100.jpg) | ![Step 101](opening_terminal/101.jpg) | ![Step 102](opening_terminal/102.jpg) |
| ![Step 103](opening_terminal/103.jpg) | ![Step 104](opening_terminal/104.jpg) | ![Step 105](opening_terminal/105.jpg) |
| ![Step 106](opening_terminal/106.jpg) | ![Step 107](opening_terminal/107.jpg) | ![Step 108](opening_terminal/108.jpg) |
| ![Step 109](opening_terminal/109.jpg) | ![Step 110](opening_terminal/110.jpg) | ![Step 111](opening_terminal/111.jpg) |
| ![Step 112](opening_terminal/112.jpg) | ![Step 113](opening_terminal/113.jpg) | ![Step 114](opening_terminal/114.jpg) |

The status LED light pipes must also be removed (images 115–116):

| | |
|---|---|
| ![Remove light pipes 1](opening_terminal/115.jpg) | ![Remove light pipes 2](opening_terminal/116.jpg) |

Final state — both housing halves separated and PCB removed (image 117):

![Fully disassembled single terminal](opening_terminal/117.jpg)

Three fully disassembled terminals with PCBs:

![Three disassembled EL5021 terminals](opening_terminal/fully_disassabled.jpg)

> ⚠️ **Watch out:** The connector block half that holds the PCB can spring apart if forced. Be especially careful near small components at the PCB edges. The photo below shows what can happen when not paying attention — a 100 nF 0603 capacitor was knocked off the board while opening:
>
> ![Broken off capacitor](opening_terminal/broken_off_capacitor.jpg)

</details>

---

### 3 — Solder the modifications

With the PCB removed, locate the analog frontend components on the **back side** of the PCB. All resistors to be modified are part of the iC-NQI frontend network and are marked in the reference images below.

**Original PCB back side:**

![EL5021 PCB back — original](modifications/EL5021_PCB_Back_orig.jpg)

**Frontend area close-up with all components to change marked in green:**

![EL5021 PCB back — frontend area annotated](modifications/EL5021_PCB_Back_IC-Frontend.jpg)

#### Step 3a — Remove the three 120 Ω termination resistors

Remove all three 120 Ω termination resistors. They are **not replaced** — their pads are left empty.

![PCB with Rs removed](modifications/EL5021_PCB_Back_Rs_removed.jpg)

*All six originally marked positions are empty: the three 120 Ω resistors and the original 4.7 kΩ resistors.*

#### Step 3b — Replace the six 4.7 kΩ resistors with 47 kΩ – 50 kΩ

Replace all six 4.7 kΩ resistors with resistors in the 47 kΩ to 50 kΩ range. Values tested and confirmed working: **49.9 kΩ**.

**Modified PCB:**

![EL5021 PCB back — modified](modifications/EL5021_PCB_Back_modified.jpg)

*Red crosses mark the removed 120 Ω resistor positions (now empty). Green marks the new 49.9 kΩ resistors.*

**Front side of the PCB** (informational — the iC-NQI IC is visible here, no modifications on this side):

![EL5021 PCB front](modifications/EL5021_PCB_Front.jpg)

---

### 4 — Reassemble the terminal

Reassembly is the reverse of disassembly:

1. Seat the PCB into the left housing part.
2. Reinsert the LED light pipes.
3. Press both halves of the front-facing terminal together by hand.
4. Place the second housing part on top and press the two halves together until all clips engage.

Step four is much easier said than done. I recommend using a combination wrench/plier tool (such as this one). With this, the terminal can be closed and pressed together firmly without leaving any mechanical marks on the housing. A fully closed Beckhoff terminal is necessary due to the tight mechanical tolerances required for proper DIN rail installation.
Verify that all clips are fully seated and the front connector block moves smoothly.

---

## Test setup

The modifications were verified on a test bench using RJ45 and M23 connectors (as used on the Heidenhain LS403) mounted on an EMC busbar:

![M23 connectors and EMC busbar](testbench_setup/testbench_M23-connectors_EMC.jpg)

1 V<sub>pp</sub> verification setup (Baumer OG73 S SN1024, with external 120 Ω termination resistors added by hand):

![1 Vpp test setup](testbench_setup/testbench_Test-1V_pp_setup.jpg)
![1 Vpp encoder nameplate](testbench_setup/testbench_Test-1V_pp.jpg)

---

## References

- [iC-Haus iC-NQI product page and datasheet](https://www.ichaus.de/product/ic-nqi/#documents) — Figure 30, page 24: combined input circuit
- [Beckhoff EL5021 product page](https://www.beckhoff.com/en-en/products/i-o/ethercat-terminals/el5xxx-encoder/el5021.html)

