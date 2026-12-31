# Tests and load

## Levels

| Level | Tests | What it proves |
|---|---|---|
| Unit | 32 | formulas, the outbox, signatures, clocks, ageing |
| Integration | 24 | protocols over real sockets, the hub with PostgreSQL, whole simulated days |
| System | 8 | the finished image from outside: start, stop, refuse, a frozen database |
| Failure drill | 1 run | cut the link, kill everything once, count what is missing. [What happened](operations.md) |
| Other people's programs | 3 | pymodbus, bacpypes3 and asyncua read the same values from the simulated plant |
| Cloud setups | 12 | the rules of the three setups |
| Load | 3 profiles | time, errors, and that no message is lost |

All of them run before every release, side by side, in about two minutes. How well it finds faults is measured [on its own](evaluation.md).

## Load

25 December 2026: one hub with half a processor, PostgreSQL and the load generator on one computer.

**300 gateways for 60 seconds, as much as 3,000 sites send:**

| | |
|---|---|
| Uploads | 18,380 |
| 95 of 100 answered within | 19 ms |
| Wrong answers | 0 |
| Messages stored | 56,578, none lost, none twice |

**More and more:** on a quiet computer it took 885 uploads a second, and the end was not reached. With other work on the same computer it got slow at about 500. In no run a message was lost, doubled or answered wrongly.

The processor was not the limit. All uploads share one connection to the database and wait for each other there. A larger hub would not help. A small pool of connections would.

## What the new tests found

Each one is fixed and has a test that fails without the fix:

| Fault | What happened |
|---|---|
| Normal did not age | healthy plants raised alarms after two or three days. [More about that](evaluation.md#what-i-got-wrong-at-first) |
| The database froze | the hub froze with it. Now it answers "later" within seven seconds, and the sites keep their messages |
| The clock of a plant went back by one second | the detection was blind for two hours |
| The disk at the site failed for a moment | an alarm could get lost |
| A drive reported its speed in percent | the reader crashed |
| A microphone was dead | it spoiled what counts as normal |
| A planned stop | was ignored, so the container was killed |

## Not tested

A live cloud account, real devices, a power cut, and a database that is far away.
