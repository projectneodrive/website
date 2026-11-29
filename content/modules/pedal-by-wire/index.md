---
title: "Pedal-by-Wire Generator"
weight: 60
url: "/modules/pedal-by-wire/"
---

**Status:** in development
<!-- TODO: last updated -->

With chainless pedal generation, the rider turns a generator, the generator charges the pack, and the motor drives the wheel. This leaves us free to put the pedals wherever we need them.

We built ours from a large drone BLDC motor and a gearbox, because the commercial version is unobtainium.

---

## Why not just buy it?

*[Barrier 1](/missing-layer/): minimum order quantity.*

This is the clearest example of that barrier in the whole project.

Chainless pedal generation is not experimental. It is in production and ships in commercial cargo bikes today. The problem is solved, and we are not claiming to have invented anything.

We found three suppliers. **All three sell business-to-business only, and none of them publishes enough to evaluate the part before entering a sales process.**

| Supplier | Public technical data | Route in |
|---|---|---|
| [Mando SPM](https://www.hlmando.com/en/solution/ev/micro-mobility/spm.do) | None. A product page, and word of mouth. | Contact form |
| [Cixi PERS](https://www.cixi.life/fr/technologie-pers) | None. Documentation is behind an NDA. | ~10 kCHF development kit |
| [Schaeffler Free Drive](https://www.schaeffler.de/en/products-and-solutions/powertrain-chassis/free-drive-generator/) | None. Sparse online presence beyond the product page. | Contact form |

None of them publishes a torque curve, an efficiency figure, a cadence range, a mass or a mechanical interface, so every route to a specification runs through a salesperson.

**Cixi is the only one we actually pursued, and the answer was unambiguous: a development kit we could not afford, for a part whose unit price is probably closer to 1 000 CHF**, with the documentation needed to integrate it available only under NDA. That is an entirely reasonable offer to a manufacturer planning a production run. It does not work for a team asking whether the concept is worth pursuing at all. An NDA on the datasheet would also stop us from publishing what we learned, and it is incompatible with our commitment to repairability.

We did not contact Mando or Schaeffler, and that is a decision rather than an oversight. With nothing published, opening a conversation means asking a large supplier to spend time qualifying a customer who wants one unit, cannot commit to volume, and intends to publish. We already know how that ends, and we would not be allowed to write down the result. **The absence of public data is itself the finding**, and recording it is the reason this section exists.

---

## What they feel like

In our experience, pedal feel differs enormously between two products that nominally do the same thing.

**Mando SPM**, which we rode at Spezi 2026: pedal input and vehicle response are plainly decoupled. You pedal, and roughly **two to three seconds later** the vehicle begins to accelerate. The lag dominates the experience. It works, but it does not feel like riding anything.

**Cixi PERS** is the opposite: a very well finished pedal experience with genuine resistance feedback, close to what a mechanical drivetrain gives you.

The contrast partly answered one of our own [open questions](#open-questions) before we had even started: a pleasant pedal feel with no mechanical connection is clearly **achievable**. What remains is how users receive it, and which feel they actually prefer.

---

## What we built

Full documentation will come later. In short: a big drone BLDC motor, an ODrive clone to drive it, and a pedal gearbox found on AliExpress. The gearbox needs a redesign because it is very noisy, but the principle seems sound.

## First, what the pedals are actually for

The efficiency of this system is worse than a chain. We know, and it does not matter, because **the pedals are not there to move the vehicle.**

A person sustains on the order of 75–150 W. A vehicle in this class at realistic commuting speeds needs several times that. Even with a perfect, lossless generator, rider input would cover only something like **20–30% of the energy required to move the vehicle**. The remainder comes from the pack regardless of how the pedals are connected.

Optimising the pedal path for energy recovery would mean optimising a rounding error: a few percent of a fifth of the total is not a design driver.

The pedals are there for a **public health** reason.

[Living Within Limits](/limits/) identifies sedentary mobility as one of the externalities of car dependency, alongside emissions and noise, and it is one of the few that a vehicle can address directly rather than by consuming less. A commute that is currently an hour of sitting becomes an hour of light, self-paced physical activity, without requiring the user to be fit enough to cycle it unassisted, arrive sweating, or own the confidence in traffic that [Designing for Humans](/humans/) identifies as a real barrier.

This changes how we think about the whole module. We treat pedalling as **a health feature that happens to return some energy**, rather than as a power source that happens to be good for you.

---

## Why chainless follows from that

Once the pedals are understood as an ergonomic and health system rather than a drivetrain, the case for decoupling them becomes much stronger.

**Effort becomes a tunable parameter.** This is the most important consequence. If the purpose of pedalling is physical activity rather than propulsion, then the *right* amount of effort is a property of the rider, not of the gearing: different fitness levels, different ages, different willingness to arrive warm. With no mechanical coupling, that relationship is configuration rather than hardware. The question *"how much effort should this vehicle ask of this person?"* can be tested across many users and conditions **without building a physical variant for each answer**, which is what makes the research method affordable, and is exactly the argument the impact strategy makes for software-configurable assistance.

**Packaging freedom.** A chain line is a hard geometric constraint running the length of the vehicle, forcing the pedals, the seat, and the driven wheel into a fixed relationship. Without it, seat and pedal positions become independent, and that ergonomic freedom is what decides whether people will use the vehicle at all.

**Drivetrain simplicity.** There is no chain or derailleur to wear out or maintain, and nothing oily is exposed to the weather along the length of the vehicle.

---

## The counter-argument

We answered the efficiency objection above, but the **repairability** objection still stands.

A chain is the most universally serviceable component in transport history. A generator and gearbox are not, and [Making It Viable](/economic/) is explicit that repairability is a disqualifier rather than a trade-off. A twenty-year vehicle whose pedal system cannot be fixed by a bike shop in 2045 has a real problem, and choosing commodity parts for the generator is still an open challenge.

---

## What failed, and what we would change

The current implementation is wayyy too noisy and heavy.

---

## Reproduce it

We will add the list of parts we used later.

---

## Open questions

- **Is there a serviceable version of this that a bike shop could repair in fifteen years?** The one we most need to answer.
- If it matters, how much of Cixi's pedal feel comes from the hardware and how much from the control loop? We now know good feel is achievable without a chain; we do not know what it costs to reach it with commodity parts.
- What assistance curve do people actually choose when they are free to choose one, and does it change over weeks of daily use?
- Does the health benefit survive contact with reality, or do riders simply turn the effort down to zero and leave it there? 

**[Feel free to contact us if you have some light to shed.](/join/)**

{{< social >}}
