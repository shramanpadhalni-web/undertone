# Decisions

Each one with what it costs and when I would look at it again.

## The thinking happens at the site

A fault doesn't wait for a network. So the gateway in the building finds faults alone, and sends a summary every ten seconds and each alarm. Less than a fifth of what it reads leaves the site.

**The price.** The central side has no raw data, so it can't try a better method on old days. A new version has to go to every site.

**Again when:** somebody wants to learn from many sites.

## Connections only go outwards

The gateway opens every connection. The hub knows no address and no key to reach a site, so whoever takes over the hub can't touch a pump.

**The price.** No remote repair and no remote update. The hub notices silence, but it can't ask why.

**Again when:** there are too many sites to update by hand. Then the gateway should fetch signed updates by itself, so the direction stays.

## Physics and a sum of evidence, not a trained model

Real examples of these faults are rare, but the physics is known. Two healthy hours are enough to start, and each alarm shows what led to it.

**The price.** It only finds faults that somebody described, and it needs design data such as the volume of the pipes.

**Again when:** there are recordings of real faults.

## Thresholds are measured, not derived

The formula in the textbook assumes that errors are independent. Real meters wander for hours. So healthy plants run, and the highest evidence they reach sets the threshold.

**The price.** It is only as good as the simulator's idea of a wandering meter.

**Again when:** there are weeks of data from a real, healthy plant. That is the first thing to redo.

## Normal gets older, but only so fast

A normal that stays fixed raises alarms about ordinary wear. One that learns again every day learns the faults too. So it follows slowly, with a limit for a day and one altogether. [How that works](signals.md#5-a-plant-gets-older)

**The price.** A fault that is as slow as ageing is only noticed when the total is used up.

## A file for each message, until the hub confirms it

The link can be cut for hours, and power can fail at any moment. Each message is one numbered file on disk. The hub stores each number once, and only then the file goes. A person can count what is waiting by looking into the folder.

**The price.** One forced write to disk for each message. That is fine for one in ten seconds and wrong for thousands a second.

## Code that can't write

My own Modbus and BACnet parts have no function for writing. It isn't forbidden, it is missing. OPC UA needs encryption and sessions, so there I use a library, and the drives must give it an account that may only read.

**The price.** I maintain two protocol parts myself, and a device with unusual habits needs work.

## Plain PostgreSQL, one table for each day

It works as a managed service on each cloud, and dropping an old day costs nothing.

**The price.** No compression, and no averages for long time ranges.

## A key and a signature for each site

The key never travels. A stolen upload is worthless after five minutes, and it goes through any load balancer.

**The price.** The hub has to know all keys, and today they are one setting. That limits the number of sites, see [Risks](risks.md).

## The trace travels inside the message

The most interesting moment for a trace is when the link is cut, and then a normal collector can't be reached. So the times are in the message, and the hub draws the trace from them.

**The price.** Two clocks are mixed, so some lengths are not exact.
