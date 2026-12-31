# Compared with OWASP and other standards

Checked on 31 December 2026. This is my own comparison, line by line with the code. It is no certificate, and nobody outside has audited it.

*Held:* there is a protection, and a test or the design shows it. *Partly:* there is one, with a known gap. *Not here:* software can't solve it.

There is no language model in Undertone, so the OWASP lists for those and for agents don't apply. What counts here is that a computer stands next to real pumps.

## [OWASP OT Top 10, 2025](https://ot.owasp.org/v/2025/the-top-10/)

OT means operational technology: the systems that move something in the real world.

| | Risk | State | In Undertone |
|---|---|---|---|
| 1 | Unknown assets, unmanaged access from outside | partly | every open port is listed, and connections only go outwards. The gateway doesn't look for devices nobody told it about |
| 2 | Devices with known vulnerabilities | partly | my own 284 packages are checked each time. None has a known hole, one is no longer maintained. The firmware of the pumps isn't checked |
| 3 | Supply chain | partly | everything by checksum, a signed image, a signed list of what is in it, a second key for approval. Today both keys are on one computer |
| 4 | Loss of availability | partly | the site works without the cloud, and one site can't use up the hub. The gateway itself is alone |
| 5 | Access control | partly | a key for each site, a token for each person, and nothing that can write to the plant. No company login yet |
| 6 | Detection and reaction | partly | alarms for a silent plant, a silent site, a missing hub and many refused calls. Odd traffic inside the plant network isn't seen |
| 7 | Zones and conduits | held | four separate networks. The drill tries from both sides to get through. Tried with containers, not on a real gateway computer |
| 8 | Awareness | not here | training is a matter of people |
| 9 | Protocols without security | partly | my Modbus and BACnet can't write, OPC UA is encrypted. But Modbus and BACnet can't prove who answers |
| 10 | Hardening | held | one program, no shell, no root, a disk it can't write to, limits for memory and processes |

2 held, 7 partly, 1 not here.

## Other lists

| Standard | How it was used |
|---|---|
| [OWASP Top 10:2025](https://owasp.org/Top10/2025/) | compared. Held: injection, insecure design, data integrity, exceptional conditions. The other six partly |
| [OWASP API Security Top 10, 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) | compared. Held: rights for each function, server side requests, inventory, use of other APIs. Five partly, and business flows don't exist here |
| [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final), zero trust | being in the network gives no rights at the hub. At the site it lets you read the screen |
| [OWASP Docker rules](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) | compared |
| [RFC 2104](https://www.rfc-editor.org/info/rfc2104), HMAC | the signature on each upload and each answer |
| [NIST SP 800-82](https://csrc.nist.gov/pubs/sp/800/82/r3/final) and IEC 62443, security of industrial systems | not compared line by line. Before a real plant, that has to be done |
| [SLSA](https://slsa.dev/spec/v1.2/) | not done. It would prove where an image was built |

## What this comparison changed

For 16 protections I took the code out again, one by one. Each time a test failed, as it should.

| Before | Now |
|---|---|
| the gateway deleted a message when anything answered "stored" | only after an answer that the hub signed for exactly this upload |
| a device that kept talking could hold up the reader, and with it the alarm "the plant is silent" | each answer has a deadline, and the silence has a watcher of its own |
| a stolen key of one site could fill the database and slow down all others | limits for pace, size and days, for each site |
| the hub took in a large upload before it checked anything | name, time and size come first |
| in the demo setup, the hub could open the gateway's screen | the screen is only in the plant's network, and the drill checks it |
| a cleared alarm had no name | it says who |
| one token for everybody who looks | one for each person |
| a new key for a site meant a gap | the old and the new one work side by side for a while |
| racks and vibration sensors only without encryption | HTTPS and an account can be set |
| the first visit to a drive had to be trusted | its fingerprint can be given before |
| on AWS the hub could call any address | only its database and HTTPS |
| no list of what is in the program | a signed one with each release, and production asks for it |
