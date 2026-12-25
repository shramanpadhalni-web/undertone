# How it was measured

## The setup

1. **1,000 healthy days** set the thresholds, for Undertone and for the fixed limits: 100 simulated plants, ten days each.
2. **1,000 other healthy days** on 100 new plants count the false alarms.
3. **700 plants with one fault each**, 100 for every kind, that neither side has seen. Size, start, speed and place are random. The fault begins somewhere in the first three days.

| Fault | Size when fully there | Grows over |
|---|---|---|
| Blocked rack | 10 to 40% | 2 to 10 hours |
| Wrong thermometer | 1 to 4 °C, up or down | 1 to 8 hours |
| Filter filling up | 30 to 150% more resistance | 2 to 10 hours |
| Layer in the heat exchanger | 20 to 80% more resistance | 2 to 10 hours |
| Leak | 0.03 to 0.5 liters per minute | at once |
| Worn bearing | 15 to 80% wear | 2 to 10 hours |
| Pump stopped | | at once |

The time counts from the first moment of the fault, when it is still close to zero. A fault that was not found counts as longer than all others. An alarm only counts as right if it names the kind *and* the place, such as rack 3 and not rack 4.

## A fair opponent

It is easy to win against a badly set limit. So the limits got the same care:

- the same 1,000 healthy days, and each limit sits just above the worst value seen there
- the same protection against wrong readings
- nine of them: chip temperature, warm-up of a rack, flow of a rack, filter pressure, tank level, supply temperature, vibration, pressure across the racks and pump speed

## Results

| Fault | Found | Half within | 9 of 10 within | Named right | Limits: found | Limits: half within |
|---|---|---|---|---|---|---|
| Blocked rack | 100 | 42.5 min | 81.5 min | 100 | 98 | 103.9 min |
| Wrong thermometer | 100 | 80.3 min | 115.1 min | 100 | 54 | 377.1 min |
| Filter filling up | 100 | 9.4 min | 19.3 min | 100 | 100 | 88.7 min |
| Layer in the heat exchanger | 100 | 67.4 min | 145.8 min | 100 | 0 | not reached |
| Leak | 100 | 2.4 min | 6.6 min | 100 | 100 | 17.8 min |
| Worn pump bearing | 100 | 83.8 min | 182.2 min | 100 | 36 | not reached |
| Pump stopped | 100 | seconds | seconds | 100 | 99 | seconds |

False alarms in 1,000 new healthy days: Undertone 0, limits 0.

## What I got wrong at first

The first version of this page counted false alarms on 200 plants, for one day each. It found one, and that looked fine. But a plant runs for longer than a day. When I let healthy plants run on, 38 of 40 had an alarm within three days, because filters fill up and every loop loses a little liquid.

Two things changed on 25 December 2026. What counts as normal now [follows ageing, within limits](signals.md#5-a-plant-gets-older). And healthy plants are measured for ten days. That has a price: half of the wrong thermometers are found within 80 minutes, before it was 36.

## A month without a visit

40 healthy plants, 30 days each:

| After | False alarm | Asks for a visit, and is right |
|---|---|---|
| 10 days | 0 of 40 | 0 of 40 |
| 20 days | 2 of 40 | 1 of 40 |
| 30 days | 3 of 40 | 28 of 40 |

## Where it does badly

50 plants for each line:

| Case | Found | Half within |
|---|---|---|
| A blocked rack and a leak at once | 50 of 50 | 24 min |
| A blocked rack whose thermometer is wrong too | 50 of 50 | 78 min |
| Filter and heat exchanger at once | 50 of 50 | 32 min |
| A pump stops, then the other one wears | 50 of 50 | 120 min |
| A rack that fills up during the first two hours | 50 of 50 | 260 min |
| **A rack that was blocked before the start** | **0 of 50** | never |
| **A rack that is blocked by 1%** | **7 of 50** | never |
| **A thermometer that is wrong by 0.1 °C** | **0 of 50** | never |

What is broken before it starts to learn becomes its normal. And small faults stay below what the meters can show.

## What the numbers can't say

**100 of 100 is not "always".** With 100 tries, the 95% confidence interval for each kind of fault starts at 96.4%.

**No false alarm in 1,000 days is not "never".** With 95% confidence it means: not more than one in about 330 days of a plant.

**The simulator and the detection share the same physics.** That is the biggest weakness of a test like this. To make it harder, each plant differs from what the detection expects, and the detection isn't told how:

- other laws for the heat exchanger and the pipes
- meters that are off from the start, and that wander over hours
- normal ageing of the filter and the exchanger, and a loop that loses a little liquid every day
- wrong readings now and then, and the noise of the other pump in every recording

A real site has more surprises than I can think of. So these numbers show that the method works, not how well it would do in your building.

**How fast a plant ages is my own estimate.** The limits for that fit the simulator. A real plant needs its own.
