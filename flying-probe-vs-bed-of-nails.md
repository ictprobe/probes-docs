> Copied from the page we already publish: https://ictprobe.com/news/flying-probe-vs-ict.html
> Figures here are the manufacturer's own specification values, not third-party test results. Prices, lead times, MOQ and freight are not published in this repository.

# Flying probe **vs** bed of nails — where the test probes actually are

The two ways to electrically test a bare board are usually compared on speed, programming effort and fixture cost. Almost nobody compares them on the consumable. Both of them reach the board through a spring-loaded probe, and the probe is the part that wears out, gets dirty and ends up on a purchase order.

## The two methods, in one screen each

**Bed of nails (classic ICT).** The board is pressed onto a fixture whose plate carries a dense field of spring-loaded probes. The probes are positioned once, by the fixture drawing, and every board that comes after that makes the same contacts in the same order. Test time per board is short because the whole net list is contacted at once.

**Flying probe.** A small number of probes ride on a moving head — one head on a unilateral machine, top and bottom heads on a bilateral one — and travel to each point in turn. No custom plate exists; the program says where to go and the machine goes there. Per-board time is longer, but nothing is built for the board, so a prototype or a low-volume run costs a program rather than a fixture. On the unilateral kind the board still lies on a fixed contact array underneath, which is itself spring-loaded and is itself a consumable.

A third arrangement shows up in our order book too: a fixture that carries probes for the power and signal feeds while a flying-probe or clamp station handles the rest. Buyers in that situation order probes from the fixture half of the description, which is why we ask which half a part number belongs to.

## What differs, from the probe's side of the hole

| What changes | Bed-of-nails fixture | Flying probe |
|---|---|---|
| Probes in play per board | The whole populated field, contacted together | A small number, reused for every point in the program |
| Who decides the layout | The fixture drawing, fixed at build time | The test program, changed by editing software |
| What wears | Tips and plungers across the field, at differing rates depending on which nets get hit hardest | Concentrated on the flying tips, because the same few probes make every contact |
| Pitch you end up needing | Set by the densest area you have to reach — this is where fine-pitch series get specified | Set by the point you must land on, not by a plate; a needle or crown tip on a coarse probe often reaches it |
| Strokes and forces | Chosen once and held: over-travel is set by the plate and lid | Repeated on demand: the carriage Z-stop and the contact-force setting are the same control surface as your probe spec |
| Changing a bad probe | Pull it from the plate and press a replacement in; the part number has to match what the plate was drilled for | Swap the tip or the whole probe in a socket; the part number is whatever the head takes |
| Where the money goes | Up front: the plate. Probes are a line item in it | Per board: cycle time. Probes become a spares line on the consumables budget |

That last row is the practical difference for anyone ordering from us. A fixture house specifies a probe once and reorders the same part number for as long as the plate lives. A flying-probe shop buys in ones and tens, as a spare, and cares more about being able to describe the part to us than about the price break.

## Where the two methods meet the same problem

Whatever produced the contact, three failure modes are ours rather than the machine's:

The honest version of this also has to say what we do **not** publish. We have no endurance figure on any series table, so there is no cycle count on this page. What we do publish is pitch, travel and force per series, from the sheet — the note on force and stroke — and the full series and parameter tables.

## What to tell us when you order

The difference between a fast quote and a wrong one is almost always four sentences. We need:

If your plate or head was built around another maker's part number, send that number. We publish a confirmed cross-reference against INGUN GKS series — the converter and the 17 confirmed pairs — and for anything not in that table we check against our own sheet and answer part by part.

## Talk to the workshop

Send the board or fixture description, the pitch you are working at and what the tip has to land on. You get an answer from the people who press the probes, not a forwarding address.

---

LH Probes · Shenzhen Dejiabao Electronics Co., Ltd. · ictprobe.com · sales@ictprobe.com
