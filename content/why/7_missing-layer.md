---
title: "The Missing Layer"
weight: 65
url: "/missing-layer/"
---

The previous chapter concluded that we cannot out-car the car without the volume that goes with it, and that the project depends on reusing existing industrial ecosystems instead of inventing our own.

When we tried, we found that for this class of vehicle **the ecosystem is closed to anyone buying fewer than a few hundred units**, and even when it does let you in, what you get still needs a lot of work before it is usable.

---

## I - What the bicycle and car ecosystems don't sell

If you are building a bicycle, you can buy almost everything. Hub standards, disc mounts, bottom brackets, headset dimensions and thread pitches are documented and largely interchangeable. Parts ship in quantities of one, usually with a datasheet, and any bike shop in Europe can service them twenty years after you bought them.

If you are building a car, the ecosystem is even larger: tier-one suppliers, a vast aftermarket and decades of standardisation.

Both ecosystems are mature, and both let a small team assemble a vehicle from parts that other people manufacture, document and support.

An intermediate vehicle falls between them, and it needs things that neither ecosystem sells:

- a kW-class drive at a compatible price-point
- a control bus that accepts more than a throttle and a brake cutoff
- steering that can be mounted on an arbitrary chassis
- a way to convert pedalling into electrical power without a chain line
- structure and enclosure for a vehicle that is neither a bicycle frame nor a full car.

Almost everything on that list exists somewhere, in production, made by someone competent. What stops us is always one of the following four things:

**1. Minimum order quantity.** The part is sold only business-to-business, in hundreds, with lead times of several months. A team that needs one unit to find out whether the concept is even worth pursuing cannot get through the sales process. The only things missing are access, transparent pricing and freely available datasheets.

**2. Sold, but not usable as delivered.** The hardware is cheap and sold in single units. It also comes with a thin datasheet and firmware written for a different application, and getting it to drive your motor reliably takes weeks of work. What you get is a part that still has to be turned into a working subsystem.

**3. Sold only as a closed system.** You can buy it, but only as a matched bundle that you may not modify, instrument or extend. Adding a function the vendor did not anticipate becomes a licensing problem.

**4. Not sold as a product at all.** Every part is a commodity, but nobody sells the *assembly*, or the interface between the parts, at this scale.

For a small team, the result is the same in all four cases: the part cannot simply be bought and used out of the box.

---

## II - Closed propulsion systems

Electric propulsion for light vehicles looks like a solved commodity problem. In practice, what is for sale is a **bundle**: motor, battery, display and throttle, sold as a matched set that speaks a closed protocol. Everything works as long as you stay inside the bundle. Once you step outside it, you find:

- undocumented or deliberately obscured communication between components
- no supported way to add a function the vendor did not anticipate
- integration of anything custom gated behind OEM agreements and volume commitments

In other words, you are buying a **system you are not allowed to modify**, which is a bummer if you want to try many variations in quantities of one.

The larger problem goes beyond our project and ties back to [Living Within Limits](/limits/): **these vehicles are usually scrapped because of their electronics**: a vendor stops supporting a display, discontinues a protocol or declines to sell a replacement controller. The mechanical parts of an e-bike routinely outlive the electronics that control them. Lock-in therefore causes premature obsolescence, which makes it a sustainability problem as well as a commercial annoyance.

A vehicle designed to last twenty years cannot be built on a drivetrain whose lifespan is set by someone else's product roadmap.

---

## III - Pedal generators sold only to businesses

Chainless pedal generation, where the rider's effort produces electricity instead of turning a chain, already exists and is in production.

We found three suppliers. All three sell business-to-business only, with minimum order quantities in the hundreds, lead times of several months, or development kits that cost more than a small car.

That is the normal situation in this category: the component is technically mature and commercially out of reach at the same time, and small teams, research groups and independent builders get stuck in the gap between the two.

---

## IV - Why firmware matters most

Field-oriented control hardware has become extremely cheap. Boards that can drive kW-class motors cost around **30 CHF**, so the silicon is not the bottleneck. What is missing is documentation and firmware. These boards are sold into neighbouring markets, with thin datasheets and control software that doesn't handle the particular demands of an e-bike hub motor: high pole count, high inductance, low Kv, and hall sensors. We could buy a specialised controller instead, but then we are back at the first barrier, or paying an order of magnitude more for it.

So the only barrier to an open, instrumentable, kW-class drive is **a few thousand lines of well-tested and documented code.**

Unlike any mechanical part, firmware costs essentially nothing to copy. One team writes it once, and every team after that gets it for the price of a download.

[VESC](https://vesc-project.com/) has already done this for electric skateboards and light EVs, and it remains the reference for what open motor control should look like, but it remains quite expensive. Our work is narrower: we are adapting the same approach to the cheapest available FOC hardware and to e-bike hub motors.

---

## V - Building parts that others can reuse

This chapter seems to contradict the previous one. [Making It Viable](/economic/) argued that bespoke components destroy economies of scale and that custom parts are a disqualifier, but bear with us:

> **"Use commodity parts" only works as a rule if a commodity layer exists.**
> Where it does not, the rule still applies one level down: *build the missing part out of commodity parts, so that it can become a commodity too.*

A part built as a one-off for our prototype and a part built to become someone else's commodity are different objects, even if they do the same job. The second kind has to be documented, has to use parts that will still be available in five years, has to be reproducible by a team that never talks to us, and has to be published under a licence that allows all of that.

That is how we hope to solve the issue. Each module exists because buying it turned out not to be viable, so we document it so that the next team doesn't have to get past the same barrier again.

**[See the modules →](/modules/)**

---

*[← Chapter 6: Making It Viable](/economic/) · [All chapters](/why/) · [Chapter 8: The law of men →](/law/)*

{{< social >}}
