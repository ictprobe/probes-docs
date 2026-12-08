> Copied from the page we already publish: https://ictprobe.com/news/fct-probe-selection-by-measurement.html
> Figures here are the manufacturer's own specification values, not third-party test results. Prices, lead times, MOQ and freight are not published in this repository.

# In an FCT fixture the probes **carry the board, not only the reading**

Both fixture types are drilled and populated the same way and take the same four LH series. What differs is the moment the lid closes: one measures parts with no supply on them, the other feeds a board that pulls current through your contacts for a whole program. That changes which figures on our tables have to hold.

## 1 · Powered or unpowered is the whole difference

On an in-circuit tester the board is not running. The instrument drives each net itself — through a resistor, across a capacitor, over a junction — and the probe is one switch inside that bridge. A designer asks it for a resistance that stays where it was built and a tip that reaches the surface. On a functional fixture the board has its own supply and clock, so the same part number is also a live conductor sitting at a printed force and stroke.

Two rows take that: the amperage row stops being headroom and becomes a comparison against what the board draws, and the environmental row — each of the four published ICT and FCT test probes is printed at **−40 °C to +80 °C** — is the only temperature statement we hold; we publish nothing about a probe warming under the rail it carries.

## 2 · What our own catalogue says the probes measure

The applications page of the 2026 catalogue lists five fields — RF, BGA, ATE, FCT, and ICT plus MDA — and prints the measurements underneath: open and short, resistance, capacitance, inductance, diode, transistor, voltage, IC and jumper measurement. Set beside the tables, they separate what a printed row governs from what our paperwork is quiet about.

| Measurement | The published row that bears on it | What our paperwork does not say |
|---|---|---|
| Open and short | Contact resistance ≤20 mΩ on LH-061, LH-078, LH-102 and LH-137 | No threshold or pass level; that belongs to the tester. |
| Resistance | The same row; the contact sits inside the value read | No lead, stub or compensation figure for any series |
| Capacitance and inductance | None | No parasitic capacitance or inductance for a probe or holder |
| Diode and transistor | Tip geometry, and the force printed at that stroke | No test current the junction sees, no permitted angle |
| Voltage | The resistance row, and nothing else | No rated voltage and no withstand figure for any family |
| IC and BGA arrays | Fine-pitch rows: centres from 0.35 mm (.014) to 0.48 mm (.019), 0.6 A and 1 A, <85 mΩ | Nothing about the signal through the array |
| Jumpers, straps and component leads | 24 tip styles with their tip diameters | No side-load allowance or wear figure |

Our sheets describe a part at rest, measured once, as new. A functional fixture asks what the same part does while a board works through it, and that comparison is not in our documents.

## 3 · The supply path is where the current row stops being a margin

The four series print **1–3 A** for LH-061 and LH-078, **3–4 A** for LH-102 and **3–5 A** for LH-137. On an in-circuit plate those ranges sit far above what a component-level stimulus pushes through one contact, so designers choose by centre spacing and read amperage as spare room. On a functional fixture the board decides: a rail brought up through a field of FCT test probes divides across whatever positions the plate gives it, and the row that governs is the one printed under the part standing in that hole.

The fine-pitch families say the same from the other side: the IC-test rows cap at **0.6 A** for LH-020 and **1 A** for LH-031, a statement about the body rather than the application. A probe built to reach a dense array is not a supply conductor. No current row of ours says whether the figure is AC or DC, and no derating curve stands behind it; both gaps are recorded on the automotive note and on the questions page.

## 4 · An acceptance limit is not a measurement budget

The **≤20 mΩ** row appears against all four ICT series and **<85 mΩ** against the fine-pitch IC families. Both are acceptance limits for a part as delivered. Why the smaller body carries the looser number is worked through on the note about force and stroke; what matters now is how the two fixture types use the figure in service.

An in-circuit reading is checked against a threshold, so a contact close to its limit still passes. On a functional fixture the contact sits inside circuitry the board itself measures — a sense line, a reference node, an analog input — and that resistance becomes part of the behaviour under test. We publish no stability figure for a contact, no low-level or wetting current, and no point at which a worn probe stops being reliable.

## 5 · What our paperwork does not settle for a functional fixture

The RoHS document people ask us about settles a different question and must be read at its own width: one sample, one material, not a result for the line, with no REACH assessment, no halogen-free statement and no ISO 9001 certificate behind it.

## 6 · What to send when the fixture is functional

Four lines make this readable against our tables: which nets carry the board’s supply and roughly how much they draw, which points are analog rather than digital, the centre spacing of the arrays the plate must reach, and how long the lid stays down. If an in-circuit plate is now asked to run functional, send what it was drilled for, since a replacement must match the hole already there.

Write that to sales@ictprobe.com. You get back the printed row for each series you name; where the fixture needs a figure our sheets do not hold, the reply says which one is absent rather than offering an estimate built to fit the question. The series tables are on the product page, the geometry half of the decision on the tip styles table, and the ordering tiers in the buying guide.

---

LH Probes · Shenzhen Dejiabao Electronics Co., Ltd. · ictprobe.com · sales@ictprobe.com
