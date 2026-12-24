# How it was measured

## The setup

1. **200 healthy days** on 200 simulated plants set the thresholds, for Undertone and for the fixed limits.
2. **200 other healthy days** count the false alarms.
3. **700 days with one fault each**, 100 for every kind, on plants that neither side has seen. Size, start, speed and place are random.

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

- the same 200 healthy days, and each limit sits just above the worst value seen there
- the same protection against wrong readings
- nine of them: chip temperature, warm-up of a rack, flow of a rack, filter pressure, tank level, supply temperature, vibration, pressure across the racks and pump speed

## Results

| Fault | Found | Half within | 9 of 10 within | Named right | Limits: found | Limits: half within |
|---|---|---|---|---|---|---|
| Blocked rack | 100 | 36.6 min | 71.7 min | 100 | 98 | 105.0 min |
| Wrong thermometer | 100 | 36.2 min | 59.7 min | 100 | 52 | 456.8 min |
| Filter filling up | 100 | 10.0 min | 21.5 min | 100 | 100 | 33.8 min |
| Layer in the heat exchanger | 100 | 67.1 min | 136.3 min | 100 | 1 | not reached |
| Leak | 100 | 2.4 min | 7.7 min | 100 | 100 | 8.6 min |
| Worn pump bearing | 100 | 84.1 min | 172.7 min | 100 | 37 | not reached |
| Pump stopped | 100 | seconds | seconds | 100 | 100 | seconds |

False alarms on 200 new healthy days: Undertone 1, limits 0.

## What the numbers can't say

**100 of 100 is not "always".** With 100 tries, the 95% confidence interval for each kind of fault starts at 96.4%.

**One false alarm in 200 days is not a rate you can plan with.** The 95% interval for a count of one goes from 0.03 to 5.6. So it could be as bad as one false alarm in 36 days. To know it better I would need more days.

**The simulator and the detection share the same physics.** That is the biggest weakness of a test like this. To make it harder, each plant differs from what the detection expects, and the detection isn't told how:

- other laws for the heat exchanger and the pipes
- meters that are off from the start, and that wander over hours
- normal ageing of the filter and the exchanger, and a loop that loses a little liquid every day
- wrong readings now and then, and the noise of the other pump in every recording

A real site has more surprises than I can think of. So these numbers show that the method works, not how well it would do in your building.

**One fault at a time.** Two at once were not measured.
