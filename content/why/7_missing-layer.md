---
title: "The Missing Layer"
weight: 65
url: "/missing-layer/"
---

The previous chapter concluded that we cannot out-car the car, and that the project depends on reusing existing industrial ecosystems instead of inventing our own.

This chapter describes what happened when we tried. For this class of vehicle, **the ecosystem is closed to anyone buying fewer than a few hundred units**, and even when it does let you in, what you get still needs a lot of work before it is usable.

---

## I - What the bicycle and car ecosystems don't sell

If you are building a bicycle, you can buy almost everything. Hub standards, disc mounts, bottom brackets, headset dimensions and thread pitches are documented and largely interchangeable. Parts ship in quantities of one, usually with a datasheet, and any bike shop in Europe can service them twenty years later.

If you are building a car, the ecosystem is even larger: tier-one suppliers, a vast aftermarket and decades of standardisation.

Both ecosystems are mature, and both let a small team assemble a vehicle from parts that other people manufacture, document and support.

An intermediate vehicle falls between them, and it needs things that neither ecosystem sells:

- a kW-class drive that can be **commanded and instrumented**, not just switched on
- a control bus that accepts more than a throttle and a brake cutoff
- steering that can be mounted on an arbitrary chassis
- a way to convert pedalling into electrical power without a chain line
- structure and enclosure for a vehicle that is neither a bicycle frame nor a full car.

None of these is impossible to obtain, and it would be dishonest to claim otherwise. Almost everything on that list exists somewhere, in production, made by someone competent. What stops us is always one of four barriers, and each one needs a different response:

**1. Minimum order quantity.** The part is real and mature, but it is sold only business-to-business, in hundreds, with lead times of several months. A team that needs one unit to find out whether the concept is even worth pursuing cannot get through the sales process. The only things missing are access, transparent pricing and freely available datasheets.

**2. Sold, but not usable as delivered.** The hardware is cheap and sold in single units. It also comes with a thin datasheet and firmware written for a different application, and getting it to drive your motor reliably takes weeks of work. You bought a component, not a working subsystem.

**3. Sold only as a closed system.** You can buy it, but only as a matched bundle that you may not modify, instrument or extend. Adding a function the vendor did not anticipate becomes a licensing problem rather than an engineering one.

**4. Not sold as a product at all.** Every part is a commodity, but nobody sells the *assembly*, or the interface between the parts, at this scale.

For a small team, the result is the same in all four cases: the part cannot simply be bought and used.

---

## II - Closed propulsion systems

At first glance, electric propulsion for light vehicles looks like a solved commodity problem. It isn't.

What is actually for sale is a **bundle**: motor, battery, display and throttle, sold as a matched set that speaks a closed protocol. Everything works as long as you stay inside the bundle. Once you step outside it, you find:

- undocumented or deliberately obscured communication between components
- no supported way to add a function the vendor did not anticipate
- integration of anything custom gated behind OEM agreements and volume commitments

In other words, you are buying a **system you are not allowed to modify**.

For a research project that rules it out, because our whole method depends on changing one variable at a time and measuring what happens.

The larger problem goes beyond our project and ties back to [Living Within Limits](/limits/): **these vehicles do not die of mechanical wear.** They die when a vendor stops supporting a display, discontinues a protocol or declines to sell a replacement controller. The mechanical parts of an e-bike routinely outlive the electronics that control them. Lock-in therefore causes premature obsolescence, which makes it a sustainability problem as well as a commercial annoyance.

A vehicle designed to last twenty years cannot be built on a drivetrain whose lifespan is set by someone else's product roadmap.

---

## III - Pedal generators sold only to businesses

Chainless pedal generation, where the rider's effort produces electricity instead of turning a chain, is not exotic. It exists, it works, and it is in production.

We found three suppliers. All three sell business-to-business only, with minimum order quantities in the hundreds, lead times of several months, or development kits that cost more than a small car.

So the part exists and works, but it is not for sale to anyone ordering fewer than a few hundred.

That is the normal situation in this category: the component is technically mature and commercially out of reach at the same time, and small teams, research groups and independent builders get stuck in the gap between the two.

---

## IV - Why firmware matters most

Firmware is different from the other gaps.

Field-oriented control hardware has become extremely cheap. Boards that can drive kW-class motors cost around **30 CHF**, so the silicon is not the bottleneck. What is missing is documentation and firmware. These boards are sold into neighbouring markets, with thin datasheets and control software that doesn't handle the particular demands of an e-bike hub motor: high pole count, high inductance, low Kv, and hall sensors. We could buy a specialised controller instead, but then we are back at the first barrier, or paying an order of magnitude more.

So the barrier to an open, instrumentable, kW-class drive is not cost, manufacturing or supply chain. **It is a few thousand lines of code that nobody has written down and published.**

Unlike any mechanical part, firmware costs essentially nothing to copy. One team writes it once, and every team after that gets it for the price of a download.

We are not the first to notice this. [VESC](https://vesc-project.com/) has done exactly this for electric skateboards and light EVs, and it remains the reference for what open motor control should look like. Our work is narrower: we are adapting the same approach to the cheapest available FOC hardware and to e-bike hub motors specifically, a combination that VESC's hardware ecosystem does not target and that its default tuning does not suit.

<!-- TODO: publish a benchmark : cost per kW, efficiency map, and thermal behaviour against both a VESC-class board, a stock e-bike controller and our 30 CHF board. -->

---

## V - Building parts that others can reuse

This chapter seems to contradict the previous one. [Making It Viable](/economic/) argued that bespoke components destroy economies of scale and that custom parts are a disqualifier, yet here we explain why we had to build our own drive electronics, controls, steering and pedal generator.

The two fit together like this:

> **"Use commodity parts" only works as a rule if a commodity layer exists.**
> Where it does not, the rule still applies one level down: *build the missing part out of commodity parts, so that it can become a commodity too.*

This changes how we work. A part built as a one-off for our prototype and a part built to become someone else's commodity are different objects, even if they do the same job. The second kind has to be documented, has to use parts that will still be available in five years, has to be reproducible by a team that never talks to us, and has to be published under a licence that allows all of that.

Every module in this project is held to that standard. Each one exists because buying it turned out to be blocked by one of the four barriers above, and each one is documented so that the next team doesn't have to get past the same barrier again.

The parts catalogue for this category does exist, but it is mostly **closed**, priced for volumes we do not have, or shipped in a state that still needs weeks of work. We are writing the open pages of it.



**[See the modules →](/modules/)**

---

*[← Chapter 6: Making It Viable](/economic/) · [All chapters](/why/) · [Build With Us →](/join/)*

{{< social >}}
