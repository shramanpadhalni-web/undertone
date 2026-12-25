# The signal processing

The idea fits in one sentence: **turn every sensor into a number that does not care about load and weather, and then watch that number very patiently.**

![From a sensor value to a named fault](diagrams/signals.svg)

Interactive version: [docs/interactive/signals.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/signals.html)

## 1. Numbers that stay still

A flow of 2.9 liters per second says little. It depends on the pressure, and the pressure depends on the load. So each reading is put together with the readings that explain it.

| Fault | The number | Why it stays still |
|---|---|---|
| Blocked rack | $`\ln\left(q/\sqrt{\Delta p}\right)`$ | In turbulent flow, pressure grows with the square of the flow. What is left is how open the rack is |
| Filter filling up | $`\ln\left(\Delta p_{filter}/Q^2\right)`$ | The same law, seen from the other side |
| Layer in the heat exchanger | $`\ln\left(R/R_{clean}\right)`$ | Resistance to heat, compared with what a clean one has at these flows |
| Leak | $`h - c\,(\bar T - 35)`$ | Warm coolant takes more room. Without that part, the level only falls if liquid is missing |
| Worn bearing | $`\ln(\text{knock}/\text{surroundings})`$ | The knock is compared with its neighbors in the spectrum, not with a fixed loudness |
| Wrong thermometer | error $`b`$ from a Kalman filter | See below |

The resistance of the heat exchanger comes from the four temperatures around it:

```math
R = \frac{\Delta T_{lm}}{Q}, \qquad \Delta T_{lm} = \frac{\Delta T_1 - \Delta T_2}{\ln(\Delta T_1/\Delta T_2)}
```

At low load the two streams nearly meet, and a tiny error of a thermometer looks like a layer. So it is only judged above 550 kW, and only while the temperature is steady. Knowing when *not* to look is half of the work.

## 2. The rack or its thermometer?

If a rack looks 2 °C too warm, there are two explanations, and they need two different people. A Kalman filter for each rack keeps four values: the temperature of the chips, of the coolant that leaves, of what the slow thermometer shows so far, and the error of the thermometer.

```math
x = \begin{bmatrix} T_{chip} & T_{out} & T_{lag} & b \end{bmatrix}^T, \qquad x_{k+1} = A(q)\,x_k + B u_k + w_k
```

The physics is in $`A`$, and it changes with the flow $`q`$. Two measurements correct it: the temperature of the chips, and the thermometer, which shows $`T_{lag} + b`$.

If power, flow and chips all agree and only the thermometer doesn't, then the only place where the difference fits is $`b`$. The filter puts it there by itself. Nobody wrote a rule for that.

## 3. A knock under the hum

A damaged bearing knocks about 150 times a second. In the ordinary spectrum the pump covers it. But each knock also makes the housing ring, at about 3,200 Hz, where the pump is quiet.

1. Take 8,192 values, 12,800 a second. That is 0.64 seconds.
2. Keep only 2,200 to 4,200 Hz.
3. Compute how strong that band is over time. This is the envelope, from the analytic signal.
4. Take the spectrum of the envelope. Now the knock stands alone, with its multiples.
5. Compare the peaks at one, two and three times the rate with the median around them.

Radio engineers know this trick well: it is how AM radio gets the voice off the carrier.

## 4. When is it enough?

A shift of half a percent, seen once, is nothing. The same shift for an hour is a fact. The cumulative sum test (CUSUM, by E. S. Page, 1954) turns that into arithmetic. With $`x_t`$ as the distance from normal, $`\sigma`$ as the usual spread and $`\delta`$ as the smallest change worth finding:

```math
S_t = \max\left(0,\; S_{t-1} + \frac{\delta}{\sigma^2}\left(x_t - \frac{\delta}{2}\right)\right)
```

Values that look normal pull $`S`$ down, and shifted values push it up. In textbook conditions, $`S`$ is the logarithm of how much better "it has changed" explains the data than "it hasn't", counted from the best starting point.

**Where the textbook stops.** The formula assumes that one reading knows nothing of the one before. Real meters wander for hours, so their errors stick together, and the textbook threshold would raise false alarms all the time. So I measured the thresholds: 100 healthy plants for ten days each, the highest evidence seen in them, plus a quarter, and never below 12. For the filter that gives 16. For the flow of the racks, where the meters wander most, it gives 2,120. A formula alone would have been off by far.

## 5. A plant gets older

A healthy filter fills up by as much as 1.5% a day in the simulator, and a loop loses up to 0.3 liters. If normal stays what it was on the first day, the evidence of that adds up too. My first version did exactly that: it looked good on first days, and within three days 38 of 40 healthy plants had an alarm.

Now normal follows what is seen, with two limits for each value: how far it may move in a day, and how far altogether.

```math
\mu \leftarrow \mu + \mathrm{clamp}\left(\frac{\Delta t}{6\,\mathrm{h}}\,(x_t - \mu),\ \pm\, a\,\Delta t\right)
```

- **In a day:** for the tank, $`a`$ is 1.3 mm. The smallest leak in the measurement moves the level by 140 mm a day. So a fault can't hide.
- **Altogether:** when the tank is 20 mm lower, about 6 liters, Undertone asks for a visit. So slow wear isn't swallowed either.

I ran 40 healthy plants for a month without a visit. After ten days, none had an alarm. After thirty, 28 asked for a visit, and they were right. Three raised a false alarm.

## 6. Wrong readings

Meters answer nonsense now and then. Before anything is judged, ten seconds are put together, and only the middle half of the values counts. A value that no thermometer can show is ignored, and the last good one is used for flow and power.

## 7. Two thermometers make a flow meter

This one is in the lab of the demo, not in the detection. Each change in temperature travels with the coolant and passes two thermometers, one after the other. Slide one curve over the other until they fit (cross-correlation), and you have the travel time $`\tau`$. The volume of the pipe $`V`$ is known, so the flow is $`V/\tau`$. In the demo, that gives 24.4 liters per second where 24.0 is right.

## 8. How often to read

When an AI job saves its model, the power of its racks drops for 45 seconds. Many building systems store a value every few minutes. In the lab you can see that one reading every ten minutes catches 1 of 10 of these drops. Worse, something that repeats faster than half your reading rate can come back as a slow wave that was never there. So the reading rate has to follow the fastest thing you need to see, not the size of the disk.
