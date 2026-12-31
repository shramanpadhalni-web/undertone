# Undertone

**Hear a data center fault before the alarm limits do.** Undertone listens to the cooling of an AI data center, knows what each value should be right now, and names the part that is going wrong while everything still looks normal.

[![Rack 3 is slowly blocked, and found](docs/media/demo.gif)](docs/media/demo.mp4)

**[Try it in your browser](https://shramanpadhalni-web.github.io/undertone/docs/demo/)**, nothing to install · [Watch the walkthrough, 5 minutes with chapters](docs/media/demo.mp4) · [Architecture](docs/architecture.md) · [The signal processing](docs/signals.md) · [How it was measured](docs/evaluation.md) · [Tests and load](docs/testing.md) · [Decisions](docs/decisions.md) · [Risks](docs/risks.md) · [When things break](docs/operations.md) · [AWS, Azure and Google Cloud](docs/cloud.md) · [Security](docs/security.md) · [Compared with OWASP](docs/standards.md) · [Why Rust](#why-rust)

> The plant is simulated. That is why I can break anything in it, and why I know the right answer every time. It has not met a real pump yet.

## The problem

One rack of AI servers in this hall takes up to 120 kW. All of that becomes heat, and liquid has to carry it away every second. If both pumps stop, the first chips overheat after 13 to 21 seconds.

The usual protection is one limit for each sensor. It is good at sudden faults and weak at slow ones. Load and weather move every value all day long, so a limit has to be set wide, and a slow fault hides in that space for hours.

## What Undertone does

| | One limit per sensor | Undertone |
|---|---|---|
| The question | Is this value too high? | Is this value right for this load, this flow and this weather? |
| A slow fault | shows up late, or never | found while all values are still normal |
| The alarm says | "rack flow low" | "rack 3 is filling up, and it is not the pump" |
| A wrong sensor | looks like a real problem | is recognized as a wrong sensor |
| A worn bearing | is heard when it is loud | is heard by its rhythm, far below the noise of the pump |
| The link to the cloud is cut | depends on the setup | nothing at the site changes, and nothing is lost |

It does this with physics and signal processing. There is no language model in it and no training on old faults. For every alarm you can see the evidence that led to it.

## Results

Each fault was tried 100 times on new simulated plants, with random size, start and speed. The limits were set with the same care on the same 1,000 healthy days.

| Fault | Undertone: half found within | 9 of 10 found within | Limits: found at all | Limits: half found within |
|---|---|---|---|---|
| Blocked rack | **43 min** | 82 min | 98 of 100 | 104 min |
| Wrong thermometer | **80 min** | 115 min | 54 of 100 | 377 min |
| Filter filling up | **9 min** | 19 min | 100 of 100 | 89 min |
| Layer in the heat exchanger | **67 min** | 146 min | 0 of 100 | never |
| Leak | **2.4 min** | 6.6 min | 100 of 100 | 18 min |
| Worn pump bearing | **84 min** | 182 min | 36 of 100 | never |
| Pump stopped | seconds | seconds | 99 of 100 | seconds |

All 700 faults were found, and all 700 got the right name and the right place. Then 100 new healthy plants ran for ten days each. **In these 1,000 days there was no false alarm**, neither from Undertone nor from the limits. [What these numbers can and can't tell you](docs/evaluation.md)

## How it finds a fault

![From a sensor value to a named fault](docs/diagrams/signals.svg)

Interactive version: [docs/interactive/signals.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/signals.html)

1. **What should this value be?** At this pressure, how much coolant should go through this rack? The answer comes from physics and from the first two healthy hours.
2. **Take away what is explained.** Load and weather cancel out. In a healthy plant, the rest stays the same.
3. **Add up the evidence.** One odd value means nothing. A small shift that stays means a lot.
4. **Name it.** Each fault moves its own value, so the alarm says which part it is.
5. **Grow old with the plant.** Filters fill up and every loop loses a little liquid. What counts as normal may follow that, but not faster than a plant ages, so a real fault can't hide in it. When enough has added up, it asks for a visit.

Behind that are a Kalman filter for each rack, envelope analysis for the bearings and a cumulative sum test for the evidence. [The math, step by step](docs/signals.md)

## From a pump to the operations team

![From a pump to the operations team](docs/diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/architecture.html)

A small computer in the building does the thinking. It reads each system in its own language:

| System | Language | Note |
|---|---|---|
| Cooling loop | Modbus TCP | |
| Water of the building | BACnet/IP | |
| Pump drives | OPC UA | encrypted, signed, with a user name |
| Racks | Redfish | |
| Vibration sensors | raw values over HTTP | 12,800 values a second, turned into one number on the spot |

It writes each message to disk, signs it and sends it out. The hub in the cloud collects from all sites. It has no way back into a building. [More about each part](docs/architecture.md)

## When things break

I ran the real programs in containers and broke them, one after another:

| What I broke | What happened |
|---|---|
| Cut the link, then started a leak | The site raised the alarm by itself. When the link was back, the hub got it with the time it really happened |
| Killed the gateway while the link was down | It came back with everything it had not sent, and still knew what normal is |
| Killed the hub, then its database | The gateway kept its messages and sent them again |
| Silenced the plant | That is an alarm too |
| Took the whole site away | The hub noticed, because nobody at the site could say so |

Then I counted: **1,334 messages sent, 1,334 arrived, none twice.** This runs before every release, and one missing message stops the release. [The way of one alarm, step by step](docs/operations.md)

## Releases

![How a new version gets into production](docs/diagrams/release.svg)

Interactive version: [docs/interactive/release.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/release.html)

Ten checks run at the same time, in about 90 seconds. The image is signed, a second person approves it with another key, and only then it goes to production. There, a real message has to come through from the plant to the database. If it doesn't, the version before comes back by itself. I tried an unsigned image, an unapproved one, an author approving their own change and a version that doesn't work. All four were stopped.

## Security

A computer next to real pumps must not become the way to them. The gateway can't write to the plant, and the cloud has no way into a building. I compared Undertone line by line with the **OWASP OT Top 10**, the list for systems that move real machines, and with OWASP's lists for web applications and for APIs. Of the 10 OT risks 2 are held, 7 partly, and one is a matter of people.

What I found and changed:

- **"Stored" has to be signed.** The gateway deletes an alarm only after the real hub says so.
- **Silence is always noticed,** also if a broken device keeps talking and holds up the reader.
- **One stolen key stays one stolen key.** It can't fill the database or slow down the other sites.

It is my own comparison, not a certificate. [All ten risks, what is only partly solved, and what I changed](docs/standards.md)

## Try it

**[Open the demo](https://shramanpadhalni-web.github.io/undertone/docs/demo/)**. It is one page, and everything runs inside your browser. You can also download `undertone.html` from the [latest release](../../releases/latest) and open it without internet.

- **The hall:** click "Block rack 3 slowly" and set the time to 10 minutes per second. Watch the evidence grow.
- Click "Stop both pumps" and see how little time is left.
- **Signal lab:** turn up the wear of the bearing. The upper spectrum hardly moves, and the lower one gives it away.
- **How it's deployed:** cut the link and watch what the site does.
- **What's inside:** what a data center is made of, what is measured there and how each part fails.

## Why Rust

The gateway is real edge computing: it sits in the building, finds faults there, and works when the link to the cloud is cut. Nobody is next to it to restart anything.

| Reason | What it means here |
|---|---|
| **Nothing around it** | One static file in an empty image, 12 MB to download. No interpreter, no shell and no packages that somebody has to patch in a hundred buildings |
| **It reads bytes from machines** | Modbus and BACnet are parsed by my own code. In C, a wrong length in a message can overwrite memory. In Rust it is an error that gets handled |
| **One detection, two places** | The same code runs in the gateway and, as WebAssembly, in [your browser](https://shramanpadhalni-web.github.io/undertone/docs/demo/). There is no second version that could behave differently |
| **Steady for months** | No garbage collector, and memory is freed at a known place |

**Speed is not the reason.** 12,800 vibration values a second are little for any language, and I haven't measured it against Python. **Python** does the checks and scripts, where nothing has to run at a site.

**The price:** Rust takes longer to write, and fewer people in building technology know it.

## Questions

**Why not machine learning?** For these faults the physics is known, and real examples of faults are rare. A model of the physics needs two healthy hours instead of a year of data, and it can say why it raised an alarm. For patterns that nobody can write down, learning would be the better tool.

**Does it control anything?** No. It reads and it tells people. A person approves each repair. The plant's own controls have to act in seconds, and they must never wait for this.

**Does it replace the alarm limits?** No. Limits are simple and they work when all else fails. Keep them.

**How big can it get?** One hub with half a processor took about 870 uploads a second on my computer, and none failed. A site sends one every ten seconds, so speed is not what ends first. The database was on the same machine, and one that is farther away lowers the number. What ends first is something else: the keys of all sites are one setting of the hub today, and clouds limit its size. That is enough for about 1,500 sites on AWS and Google Cloud and about 600 on Azure. [More about the load](docs/testing.md)

## Status

**Works today:** the simulated plant, the detection, the gateway with five protocols, the hub, traces, the failure drill, signed releases with approval and automatic return, and setups for three clouds that pass their tests.

**Not proven yet:**

- No real pump, controller or building has met it. Three independent programs read Modbus, BACnet and OPC UA from the simulated plant and got the same values.
- The cloud setups have not run in a live account.
- Two faults at once were only tried in four combinations.
- How fast a plant may age is my own estimate. A real one needs its own numbers.
- The first two hours have to be healthy, because that is when it learns what normal is.
- No outside person has attacked it.

## Source

The source is private. I'm happy to walk through it or give read access for a review. Contact via [LinkedIn](https://www.linkedin.com/in/hemchandrapadhalni/).

All data is simulated. The sizes are typical design values, not those of a real building. The text, the demo and the media here are licensed under [CC BY-NC-ND 4.0](LICENSE).

---
Hem Chandra (Shraman) Padhalni · AI Practice Head · Forward deployed architect · Technology leadership
