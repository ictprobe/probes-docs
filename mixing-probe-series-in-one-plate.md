> Copied from the page we already publish: https://ictprobe.com/news/mixing-probe-series-in-one-plate.html
> Figures here are the manufacturer's own specification values, not third-party test results. Prices, lead times, MOQ and freight are not published in this repository.

# When one plate carries **more than one series**

A production ICT plate seldom holds one probe type. The supply rails want the series with the higher printed current row, a dense array wants the **1.27 mm** or **1.00 mm** one, and a board with both ends up with two or three part numbers in it. Mixing ICT fixture probes from two series in one plate is a normal build, not a compromise. What it changes is the paperwork: our figures are printed per series, so a mixed plate carries several sets of them at once. Here is which row still governs each position, and which question our documents simply do not answer.

## 1 · What each series brings to the plate

The four ICT fixture probes we publish tables for are separated by the centre spacing they can live at, and each carries its own current row, its own set of force options and its own holder codes. Read down a column and you have a part; read across and you have a shopping list. What a mixed plate does is inherit a column at a time.

| Series | Minimum centres | Current | Spring force options | Holder codes published | Gold, µin |
|---|---|---|---|---|---|
| LH-061 | 1.00 mm (.039) | 1–3 A | 1.0 N (3.6 oz) | LHR061-4W · -4C · -4DX | 8 |
| LH-078 | 1.27 mm (.050) | 1–3 A | 1.0 / 1.5 / 2.0 N (3.6 / 5.4 / 7.2 oz) | LHR078-08E · -08G · -08HE · -08DX | 10–12 |
| LH-102 | 1.91 mm (.075) | 3–4 A | 1.0 / 1.5 / 2.0 / 2.8 N (3.6 / 5.4 / 7.2 / 10.1 oz) | LHR102-4W · -4S · -4FL | 10–12 |
| LH-137 | 2.54 mm (.100) | 3–5 A | 1.0 / 1.5 / 2.0 / 2.5 / 3.0 N (3.6 / 5.4 / 7.2 / 9.0 / 10.8 oz) | LHR137-4W · -4S · -4FL | 10–12 |
| LH-020 · LH-031 **(fine-pitch IC families)** | from 0.35 mm (.014) to 0.48 mm (.019) | 0.6 A · 1 A | 10 gf · 25 gf, at the stroke printed in that row | none published beside these lines | 10 · 20 |

The last row matters because that is where a mixed plate usually comes from: the coarse positions stay on the ICT series tables, and the fine-pitch array is filled with IC bodies whose columns are set out in the note on shaft diameters under 1.00 mm. Two tables on one drawing is not an error. It is what a plate of that kind looks like on paper.

## 2 · The resistance row does not split

All four of the ICT series print the same contact-resistance limit — **≤20 mΩ** — so a plate that combines LH-061 at the fine end with LH-137 at the coarse end still has one resistance row across those positions. Nothing about mixing changes it, and we would not add a fifth figure to describe the combination.

The split appears when IC-family bodies join the plate. The fine-pitch rows print **<85 mΩ**, a looser limit on a smaller probe, and the note on force and stroke explains why the two numbers sit on one site rather than being reconciled into one. What we cannot do is average them. A board report that quotes one figure for a plate carrying both families is describing a part that does not exist; the number belongs to whichever body is on that net.

One caution that applies more strongly to a mixed plate than to a single-series one: every resistance row above is a **new-part** limit. We publish no worn-probe threshold, so two series ageing at two different rates is not something our tables let you predict. It is the reason the maintenance note names its blank rows instead of filling them.

## 3 · Current is read position by position

Two of the series — LH-061 and LH-078 — print **1–3 A**; LH-102 prints **3–4 A** and LH-137 prints **3–5 A**. In a plate that mixes them, that spread is the practical reason a designer puts a heavier series on the supply rail and keeps the fine-pitch body for a signal point: the row printed under the part you chose is the row that carries your net. The four ranges, and the fact that no derating curve stands behind any of them, are set out in the note on current and automotive fixtures.

What we do not publish is the plate-sized version of that question. There is no combined amperage figure for a fixture with, say, power pins on LH-137 and everything else on LH-078, because our paperwork has no such measurement in it. A shared bus, a return path through neighbouring probes, a thermal figure for a dense cluster of live positions — none of those has a row on any page of our catalogue, and we will not estimate one in an email. If your current path depends on that kind of sum, the number has to come from your side of the build, and we will read it alongside the part we shipped.

## 4 · Travel and body length come in more than one set

Three of the four series print **4.3 mm (.169)** working stroke and **6.35 mm (.250)** maximum. LH-061 is the one that prints a choice: **3.0 mm (.118)** or 4.3 mm working, with **3.9 mm (.153)** or 6.35 mm maximum. So a plate that carries LH-061 beside LH-078 can genuinely contain two travel classes, and the phrase “the stroke of this fixture” stops being a single number the moment someone asks which position you mean.

Body length behaves the same way and is easier to miss, because it is encoded in the part number rather than in a column: the trailing digits are the overall length printed in that series’ table, in millimetres, with the inch equivalent beside it — see how to read an LH part number. Mixed lengths across a plate are normal. What decides whether they fit together is your stack height, which lives on your drawing, not in ours: we check a length against it when you send it, and that comparison is a written answer rather than something you can look up here.

There is a third row to keep separate. Spring force is only meaningful at the stroke our sheet names beside it, so a 1.5 N option on LH-078 and a 1.5 N option on LH-102 are not interchangeable numbers at a mixed plate’s working point. We publish no force at other strokes and no force-versus-travel curve for any series.

## 5 · The holder line is the one a mixed plate doubles

Receptacle codes are published per series, and they are not interchangeable between series: LH-061 goes with the **-4W / -4C / -4DX** codes, LH-078 with **-08E / -08G / -08HE / -08DX**, and LH-102 and LH-137 each with their own **-4W / -4S / -4FL** set. The receptacle note lists those and records what the letters after the dash still have to be confirmed for.

For a single-series plate that is one line item. For a mixed build it becomes one line per family, and the part worth reading carefully is the one under the holder rather than the one under the probe: it is the socket that sets how thick the mounted stack comes out and whether the pin is held or free. Two series in one plate can therefore mean two different mounted heights even where both probe bodies look the same on the table, which is why an order that names only probe part numbers gets a question back rather than a confirmation.

## 6 · What our paperwork does not settle

None of that makes a mixed plate a risky build. It makes it a build whose numbers have to be read one column at a time, which is a different request from the one a single-series datasheet answers. It is also why we do not put a “compatible with any series” claim on a page: the tables for our four ICT fixture probes were built separately, and the honest document for a mixed fixture is a position list, not a compatibility matrix.

## 7 · What to send when the plate is already mixed

Four details turn this from a general question into something our files can be read against: which series sits at which pitch, which nets carry current and how much, the stack height your plate was built to, and the holder codes already in it — or the markings stamped on the parts if the build predates any paperwork you have. If the mix came from an INGUN reference rather than from our tables, the cross-reference page shows what we map and this note shows what we do not.

Write that to sales@ictprobe.com, or open the buying guide if the question is really about how to order the two sets. You will get the printed row for each series you named, and where a mixed plate asks for a figure our paperwork does not carry, you will be told which row is missing instead of being handed a number assembled for the occasion.

---

LH Probes · Shenzhen Dejiabao Electronics Co., Ltd. · ictprobe.com · sales@ictprobe.com
