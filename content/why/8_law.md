---
title: "The law of men"
weight: 70
url: "/law/"
---

[Chapter 5](/physics/) covered the laws of nature. This chapter covers the laws written by people, which decide where a vehicle may ride, who may ride it, and what it has to be fitted with.

We describe the Swiss rules, because that is where we build and test. The main source is the ordinance on technical requirements for road vehicles ([OETV, RS 741.41](https://www.fedlex.admin.ch/eli/cc/1995/4425_4425_4425/fr), version of 1 October 2026), completed by the [moped fact sheet](https://www.ocn.ch/sites/default/files/2025-07/Prescriptions_relatives_admission_utilisation_cyclomoteurs_20250701.pdf) of the Neuchâtel vehicle office (OCN).

We are engineers reading legal texts, so this page is a working reading. Every point not yet verified by a legal team is marked **(to confirm)**.

---

## What the law gives each kind of vehicle

Three practical advantages that matter to a daily user emerge from the law:

- riding without a number plate, vehicle insurance or driving licence
- parking easily, in bicycle or motorcycle spaces
- riding faster than 45 km/h

Bicycles, 25 km/h e-bikes and e-scooters get the first two. Fast e-bikes, heavy cargo bikes and 45 km/h mopeds keep easy parking and lose the first. Motorbikes and scooters get parking and speed. Cars and quadricycles get speed only.

No category offers all three. Each step up in speed costs a plate, insurance and a licence, and above 45 km/h only motorbikes keep easy parking.

---

## The Swiss categories a véli can fall into

| | Light moped | Heavy moped | Fast moped | Light motorcycle | Light quadricycle |
|---|---|---|---|---|---|
| OETV article | 18 let. b | 18 let. e | 18 let. a | 14 let. b ch. 1 | 15 al. 2 |
| Speed | motor active up to 25 km/h with a seat, 20 km/h without | motor active up to 25 km/h | 30 km/h on motor alone, assistance up to 45 km/h | 45 km/h | 45 km/h |
| Power | 0.5 kW | 2 kW | 1 kW | 4 kW | 4 kW open, 6 kW with a closed body |
| Mass | 250 kg total, laden | 450 kg total, laden | 200 kg total | no limit with two wheels | 425 kg empty |
| Wheels | any number | several tracks only | two wheels, single track, one seat | two wheels | four wheels |
| Width | 1.00 m | 1.00 m | 1.00 m | 1.00 m | EU rules |
| Technical rules | moped rules (art. 175 to 181b) | moped rules (art. 175 to 181b) | moped rules (art. 175 to 179b) | motorcycle rules and EU 168/2013 | motor-vehicle rules and EU 168/2013 |

The power limit is the maximum 30-minute power (art. 46 al. 2 let. b). In practice, this allows short peaks above the limit **(to confirm)**.

Since 1 July 2025, a seated light moped may be driven by its motor alone up to 25 km/h, without pedalling.

Article 16 has one more rule that matters to us. Two wheels on the same axle whose tyre contact centres are at most 460 mm apart count as a single wheel. A narrow four-wheeler built from two such pairs is therefore classed as a two-wheeler.

---

## Three legal steps for a véli

| | Step 1: 25 km/h | Step 2: 45 km/h | Step 3: above 45 km/h |
|---|---|---|---|
| Swiss category | Light moped | Light motorcycle with twin wheels | Motorcycle with twin wheels |
| Rules | Moped rules only | Motorcycle rules and [EU 168/2013](https://eur-lex.europa.eu/eli/reg/2013/168/oj) | The same, plus ABS or combined braking |
| Bike lanes | Yes | No | No |
| Parking | Bicycle spaces | Motorcycle spaces (to confirm) | Motorcycle spaces (to confirm) |
| Plate and insurance | None | Required | Required |
| Licence | None from age 16 | A1 (to confirm) | A1 or A (to confirm) |
| Bicycle parts | Yes | Partly, tyres need an approval mark | Mostly excluded |
| Vehicle approval | None | Type approval or single-vehicle approval | Type approval or single-vehicle approval |

We work on step 1 today. The later steps are documented here because the choice of architecture now decides whether they remain possible.

---

## Step 1: the light moped

A light moped has the legal status of a 25 km/h e-bike. According to the OCN fact sheet, it needs no plate, no registration and no type approval, and the maker is responsible for compliance. It rides on bike lanes under the same rules as bicycles. From age 16 no licence is needed, and from 14 a category M licence is. A helmet is recommended and not mandatory.

The category sets four limits on the design:

- 0.5 kW of motor power
- 25 km/h with the motor active
- 250 kg in total, laden
- 1.00 m of width

Mass is the hardest of the four. The ordinance counts 65 kg per seat, which leaves the following budget for the empty vehicle and its cargo:

| Configuration | Vehicle and cargo |
|---|---|
| Driver alone | 185 kg |
| Driver and an adult passenger | 120 kg |
| Driver, passenger and 30 kg of cargo | 90 kg |

The seat count may go up to a driver, one passenger and two child seats, or a driver and four child seats (art. 180).

The required equipment is:

- Two effective brakes, front and rear, that stay safe in rain and on long descents (art. 178 al. 3). Both together must reach 3.0 m/s² of deceleration, and each alone 2.0 m/s² (annex 7).
- On a vehicle with several tracks, a brake has to act equally on both wheels of an axle, and one brake must lock mechanically and hold the laden vehicle on a 12% slope (art. 178 al. 4).
- A white front light and a red rear light visible at 100 m at night, a rear reflector, side reflectors on a multi-track vehicle, and pedal reflectors (art. 178a).
- Turn indicators as soon as the body is closed (art. 178 al. 6).
- A bell, or an approved horn (art. 178b).
- "Appropriate" tyres (art. 178 al. 2). The text names no approval mark, so bicycle tyres are acceptable in our reading.
- A design that makes it hard to raise power or speed by modification (art. 177 al. 2).
- Pedals or footrests at each seat (art. 175 al. 4). The text does not require a pedal drive.

Regenerative braking is allowed as long as one brake is a friction brake.

---

## What this means for our modules

**[Pedal-by-wire](/modules/pedal-by-wire/).** The federal roads office (FEDRO) confirmed to us in writing in October 2026 that a pedal generator is acceptable on a light moped, on one condition: no propulsion above 25 km/h. Because the rider's effort goes through the motor, it is cut off too. On a chain e-bike the rider can push past 25 km/h, and on our vehicle only a descent can. The generator may keep charging the battery above 25 km/h, which we were told by email.

**[Steer by cable](/modules/steer-by-cable/).** We found no specific rule for the steering of a moped beyond article 178 al. 1, which asks for a frame, steering, fork and wheels that are "sufficiently strong" **(to confirm)**.

**[Corner module](/modules/corner-module/).** Bicycle forks, rims, tyres and disc brakes are acceptable in step 1. The parking brake on a 12% slope requires a mechanical lock.

**Enclosure.** A closed body brings turn indicators and side reflectors, and it counts in the 1.00 m of width.

**[Motor control](/modules/foc-firmware/).** Two hub motors fit in the 0.5 kW limit if the firmware limits the 30-minute power.

---

## Step 2: 45 km/h

The fast moped category, which covers 45 km/h e-bikes, is closed to us. It requires a single track, two wheels and a single seat, and it stops at 200 kg in total.

The route we see goes through article 16. Two pairs of twin wheels, each at most 460 mm apart, make a light motorcycle with two wheels in the legal sense. The ordinance already names "light two-wheel motorcycles with several tracks" (art. 151 al. 2). Whether two wheels on independent tilting arms count as twin wheels is a question we still have to put to the authorities **(to confirm)**.

The category allows 45 km/h and 4 kW, with no limit on empty mass and 250 kg of payload. In exchange, the motorcycle rules and EU Regulation 168/2013 apply:

- tyres with an approval mark (art. 58 al. 7)
- two independent service brakes, and a parking brake that holds the laden vehicle on an 18% slope (annex 7)
- dipped beam, tail light, stop light, rear reflector and indicators (art. 140)
- a left mirror (art. 143)
- a plate, insurance, a licence and an approval of the vehicle **(to confirm)**
- no access to bike lanes **(to confirm)**

Bicycle forks, rims and hub motors remain possible if the complete vehicle passes the tests.

A track of 460 mm is too narrow for a vehicle that does not lean in corners at 45 km/h, so step 2 requires a tilting chassis.

The EU regulation also excludes from the moped class any vehicle whose seat reference point is 540 mm or lower. If this applies in Switzerland, it limits how reclined the seating position can be **(to confirm)**.

---

## Open questions

These are the points we have not yet settled with EPFL legal services or FEDRO:

1. Whether two wheels at most 460 mm apart, each on an independent tilting arm, count as twin wheels under article 16. (They should, as that is what the MP3 scooter does.)
2. Whether the power limit is the 30-minute power, with short peaks allowed above it. (Many products on the market already work this way.)
3. Whether cable steering is acceptable under article 178 al. 1.
4. Whether a Swiss single-vehicle approval is possible for a research prototype in step 2.
5. Whether the EU exclusion at a 540 mm seat reference point applies in Switzerland.
6. Insurance and parking rules for each category, and the licence and helmet rules for step 2.
7. Bike-lane access and approval for the heavy moped, which allows 2 kW and 450 kg at the same 25 km/h.

---

*[← Chapter 7: The Missing Layer](/missing-layer/) · [All chapters](/why/) · [Build With Us →](/join/)*

{{< social >}}
