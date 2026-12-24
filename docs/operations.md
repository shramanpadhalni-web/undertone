# When things break

## A cut link, step by step

![What happens when the link is cut](diagrams/link-cut.svg)

Interactive version: [docs/interactive/link-cut.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/link-cut.html)

## The drill

Before every release, a script starts a site and a hub in containers and breaks them. The plant runs 200 times faster than real time, and the programs run normally. It takes about 85 seconds.

1. The site learns what normal is.
2. The link is cut, and a leak begins. The site has to find it alone, and the hub must not know yet.
3. The gateway is killed while the link is down. It has to come back with everything it had not sent.
4. The link is back. The alarm has to arrive with the time it really happened.
5. The hub is killed, and then its database.
6. Somebody tries to clear the alarm without the token of the site. That has to fail.
7. The plant goes silent. That has to raise an alarm.
8. The messages are counted. Each number the gateway ever gave out has to be in the database, once.
9. The whole site disappears, and the hub has to notice.

The last recorded run: **1,334 messages sent, 1,334 arrived, none twice.** If one is missing, there is no release.

## The way of one alarm

This is the leak from step 2, as it was recorded:

| Step | Where | Time |
|---|---|---|
| Read the plant | Gateway | 1 ms |
| Look for faults | Gateway | under 1 ms |
| Write to disk | Gateway | under 1 ms |
| **Wait on disk** | Gateway | **7.6 s**, while the link was cut and the gateway was killed and started again |
| Send | Gateway | 1 ms |
| Check the signature | Hub | 1 ms |
| Store | Hub | 6 ms |

Usually, a trace is collected on the way and needs a connection. Here the connection is what breaks. So each message carries its own times, and the hub builds the trace when the message arrives. One alarm is one trace, even if it waited for hours or was sent twice.

It goes out in the OpenTelemetry format (OTLP), which most tracing products can read. I use Jaeger. Every alarm is traced, and one of a hundred readings. If the trace system is slow or gone, traces are dropped and counted, and messages never wait for them.

## What the operations team sees

- **A fault** at any site, with the part and the time.
- **A silent site.** The people there may not be able to call.
- **Trouble with the database.**
- **A missing hub.** A dead hub can't report itself, so this alarm looks from the outside, and missing data counts as bad.

Numbers are offered at `/metrics` for Prometheus. Logs are one line of JSON for each event.

## Releases

![How a new version gets into production](diagrams/release.svg)

Interactive version: [docs/interactive/release.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/release.html)

Ten checks run at the same time: tests, code rules, the image, the three cloud setups, secrets in any commit, known holes in libraries, other people's protocol programs, and the drill. Together they take about 90 seconds.

I also try the ways around the rules:

| What I tried | What happened |
|---|---|
| An image that nobody signed | Refused |
| Signed, but not approved | Refused |
| The author approves their own change | Refused |
| Approved, but it doesn't work | The version before was back after 27 seconds |

"Healthy" is not enough to stay in production. A program can answer a health check and still lose every message. So a real message has to come through, from the plant to the database.

All of this ran on one computer, with two keys that I hold myself. In a team, the second key belongs to somebody else.
