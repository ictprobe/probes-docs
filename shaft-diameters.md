# Three shaft diameters, *not one*, under 1.00 mm centres

An enquiry for fine pitch IC test probes usually carries one measurement: the spacing of the test points. Our own tables print three diameters beside it, and whether a probe clears its neighbours is settled by those. Here they are, because we have quoted the pitch on this site many times and never the metal.

## 1 · The columns, named the way our drawing names them

The dimension plate on the IC probe pages says what each letter points at before any number, and the same letters sit in other makers' tables meaning something else.

| Column | What our dimension drawing labels it | What it settles in a fixture |
|---|---|---|
| ØA | diameter of the tip-side shaft section | whether the moving part stays inside the pad at your closest spacing |
| ØB | barrel diameter | the hole the plate holds, and the body standing between neighbouring probes |
| ØC | tail diameter | what the back half of the plate, or a socket, has to accept |
| L | overall length | how much closed height the probe takes up |
| A1 / B1 / C1 | plunger, barrel and tail lengths | how much of each section sits above the plate once seated |

One caution about our own sheets: the printed header groups the three diameters under one phrase and the three lengths under another, while the drawing separates all six. We follow the drawing, so where this note says barrel it means ØB, not the whole probe.

## 2 · What each fine-pitch family prints

Three families and every row we have read off our sheet; where a diameter changes with the length option, both printed values appear.

| Family | Minimum centres | ØA | ØB | ØC | L | Full travel | Force | Current |
|---|---|---|---|---|---|---|---|---|
| LH-015 | 0.30 (.012) to 0.45 (.018) | 0.07 (.002) | 0.15 (.005) | 0.07 (.002) | 5.7 (.224) / 10.5 (.413) | 1.0 (.039) | 10 gf / 12 gf | 0.5 A |
| LH-020 | 0.35 (.014) to 0.45 (.018) | 0.10 (.003) / 0.12 (.004) | 0.20 (.007) | 0.10 (.003) | 5.7 (.224) / 12.6 (.496) | 1.0 (.039) / 2.2 (.086) | 10 gf / 13 gf | 0.6 A |
| LH-031 | 0.38 (.015) to 0.48 (.019) | 0.15 (.005) / 0.20 (.007) | 0.31 (.012) | 0.15 (.005) | 3.3 (.130) to 12.6 (.496) | 0.35 (.013) to 2.00 (.078) | 10 gf to 25 gf | 1 A |

Two patterns there matter more than any single figure. **ØA moves inside a family and ØB does not:** most LH-031 rows carry 0.15 mm at the tip side and the two built at 6.7 mm carry 0.20 mm, yet every LH-031 row keeps 0.31 mm at the barrel. LH-020 repeats it at the other end, 0.10 mm on the 5.7 mm parts against 0.12 mm on the single 12.6 mm row.

The tail does not always mirror the tip either. On most rows ØC repeats the ØA figure, which is how a part number looks symmetrical at a glance. Three rows break it: the two LH-031 parts at 6.7 mm put 0.20 mm at the tip against 0.15 mm at the tail, and on LH-020FB-12.6 the printed inch values differ too, 0.12 mm (.004) beside 0.10 mm (.004).

## 3 · The barrel is the figure your layout argues with

The spacing column is a minimum rather than a slot: it states the closest centres a family is drawn to sit at. The barrel is the part standing between two of them, and it does not shrink because a board gets tighter, so the barrel rather than the pitch decides whether a dense row can be probed from above.

The three barrel figures we publish for fine pitch IC test probes are **0.15 mm**, **0.20 mm** and **0.31 mm**, and they match the digits of LH-015, LH-020 and LH-031. We are deliberately not turning that into a rule. LH-020 also prints a tip-side 0.12 mm, so the digits describe one column rather than the part. And our ICT / FCT tables for the four series at 1.00, 1.27, 1.91 and 2.54 mm centres carry spacing, stroke, force, current and resistance with no diameter column, so nothing on this site lets anyone check whether 102 or 137 is a millimetre figure. Read a family number as a size only when a table beside it prints it as one, which is the same reasoning as reading an LH part number.

## 4 · The tail diameter, and the socket line missing beside it

If ØC is what a socket has to take, the next question is which socket — and here we must be exact about our paperwork. The receptacle codes this site publishes — the LHR and LHPR strings, with the INGUN KS conversions beside them — are listed against the ICT / FCT series, and the receptacle note spells out how each suffix letter in one of those strings behaves.

Against the fine-pitch families, the rows above print a tail diameter and stop. No socket code sits beside the LH-015, LH-020 or LH-031 lines we transcribed, so we will not match a 0.07 mm or 0.15 mm tail against a socket sized for another family. We will confirm that pairing in writing for the part number you are specifying, because the tail figure is on the sheet even though the socket is not. Some columns exist for one family and not another, and a table with every cell quietly filled would be a table somebody typed rather than read.

## 5 · What these diameters do not tell you

Nobody publishes cycles either. There is no endurance number in our paperwork for these families; the note on force and stroke goes further into what our force values are measured at.

## 6 · Where a diameter stops being a table entry

A diameter becomes a decision the moment it meets your board, because the same 0.20 mm barrel that clears one layout is the reason another cannot be probed from above.

The useful order of work is the reverse of the order the numbers arrive in: pick the spacing your board allows, check which barrel can stand at it, then choose the tip against the pad. The published tip codes carry their own diameters on a separate page for that reason, and those describe the point of a tip rather than the body under it. If you are coming from a larger grid, the buying guide sets out what we need before a part number is worth quoting.

LH Probes · Shenzhen Dejiabao Electronics Co., Ltd. · ictprobe.com · sales@ictprobe.com

Source page: https://ictprobe.com/news/three-shaft-diameters.html
---

LH Probes · Shenzhen Dejiabao Electronics Co., Ltd. · ictprobe.com · sales@ictprobe.com
