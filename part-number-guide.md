# How to read an *LH* part number

Take one from our own catalogue: `LH-031FB-5.7`. Four positions, and each one answers a different question a fixture designer is asking. Below is what we can prove straight out of our specification tables — and the one position we still confirm at the factory before we quote.

## The four positions

| Position | In `LH-031FB-5.7` | What it answers | How sure are we? |
|---|---|---|---|
| **1 · Brand and family** | `LH-031` | Which probe family, which sets the barrel diameter and the spring inside it | Provable — every family has its own specification table |
| **2 · Head and tail codes** | `FB` | Which tip shape is on the front and which termination is on the back | Partly — see the caveat below |
| **3 · Overall length** | `5.7` | Total length **L** in millimetres, board to tip | Provable — matches column L in the table |
| **Not in the number** | — | Spring force, tip plating thickness | Force is a separate column; the gold thickness is not encoded in the number either, and is published per series in µin over the nickel |

## The last number is length. We can show it.

This is the position buyers most often guess wrong, so here it is against the catalogue columns. In each row the trailing figure equals the **L (total length)** printed in that series' table, in millimetres, with the inch equivalent in brackets.

| Part number | L printed in table | Trailing digits | Match |
|---|---|---|---|
| `LH-015BB-5.7` | 5.7 (.224) | 5.7 | yes |
| `LH-015BB-10.5` | 10.5 (.413) | 10.5 | yes |
| `LH-020BB-5.7` | 5.7 (.224) | 5.7 | yes |
| `LH-020FB-12.6` | 12.6 (.496) | 12.6 | yes |
| `LH-031BB-6.7` | 6.7 (.263) | 6.7 | yes |
| `LH-031BB-7.6` | 7.6 (.299) | 7.6 | yes |
| `LH-031FB-12.6` | 12.6 (.496) | 12.6 | yes |

Length is not the same thing as travel. For `LH-031BB-5.7` the table prints **L 5.7 mm**, **A1 (plunger) 1.10 mm**, **B1 (barrel) 4.0 mm** and **full travel 1.0 mm**. If you are designing a fixture, the travel figure is the one your spring travel budget needs; the length is the one your plate thickness needs. Ask for both.

## The letters are the part we will not guess

Our catalogue draws the head shapes on a separate plate — codes `B4`, `B5`, `B6`, `D`, `F`, `G`, with the tip angles marked at 60°, 70° and 90°. Those letters do appear inside part numbers, so the first letter is a head shape.

The second letter is where we stop. In the LH-020 table, `LH-020BB-5.7`, `LH-020DB-5.7` and `LH-020DD-5.7` carry **identical** shaft diameters, lengths, plunger and barrel lengths, travel, force (10 gf), current (0.6 A) and contact resistance (<85 mΩ). Three different codes, one identical set of numbers.

The same caution applies to the two rows in the LH-031 table that repeat with different forces. We would rather hold a quote for a day than ship a probe on a guess.

## Where the family number puts you

Our 2026 catalogue lists **66 published series and part families**. The number after LH is a family, not a size, so it does not scale — LH-137 is not a bigger LH-031. It is a different barrel, a different spring and a different current rating.

Pitch is the other thing people read out of a part number that is not there. It is printed as **Centers** — the minimum test-point spacing the probe can sit at. `LH-061` is 1.00 mm (.039), `LH-078` 1.27 mm (.050), `LH-102` 1.91 mm (.075), `LH-137` 2.54 mm (.100). On the fine-pitch side, LH-020 covers 0.35–0.45 mm and LH-031 covers 0.38–0.48 mm.

## Send us a number, we confirm in writing

If you are replacing a probe you already use, the fastest route is the part number in front of you plus the pitch and travel your plate needs. We read the number against our own tables, tell you which LH family matches, and say plainly when nothing matches.

Next note: what the spring force figures actually mean, and why newtons and grams-force are not the same request.

LH Probes · Shenzhen Dejiabao Electronics Co., Ltd. · ictprobe.com · sales@ictprobe.com

Source page: https://ictprobe.com/news/lh-part-number-explained.html
---

LH Probes · Shenzhen Dejiabao Electronics Co., Ltd. · ictprobe.com · sales@ictprobe.com
