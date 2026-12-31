# Security

A system that reads a building's cooling must not become the way into it. That is the first rule here.

## What an attacker would try

| Try | What stops it |
|---|---|
| Reach the plant through the cloud | The hub has no way to a site. Every connection starts at the site |
| Reach the plant from the site's uplink | Two separate networks. The drill checks that neither side can reach through |
| Take over the gateway and move a pump | My Modbus and BACnet code can't write. For OPC UA, the drives must give an account that may only read |
| Put another device in place of a drive | Its certificate is not the remembered one, so it is refused |
| Send false messages to the hub | Each site has its own key. The signature (HMAC-SHA256) covers the time, the path and the whole body |
| Send an old upload again | It is refused after five minutes. Before that, its messages are already there and are ignored |
| Answer "stored" in place of the hub | The answer is signed too. Without it, the gateway keeps its messages |
| Use a stolen key to stop the hub | Each site has limits for pace, size and days |
| Send strange data | Name, time and size are checked first, then the signature, then the shape and the dates |
| Clear an alarm to hide a fault | Needs a token, and the log says whose |
| Put a false database in front of the hub | The certificate and the name of the database are checked. A test with a false one runs every time |
| Bring in a changed image | Production only starts what is signed and approved, with two different keys |
| Use a hole in a library | 284 packages are compared with a list of known holes in every check. The last run found none. One of them, `chrono`, comes with the OPC UA library and is no longer maintained |

## Inside the container

The image contains one program and nothing else: no shell and no package manager. It runs without root, on a file system it can't write to, with all special rights taken away.

## What is not covered

- **BACnet and Modbus are open by design.** They have no encryption and, as used here, no sign-in. Whoever is inside the plant network can read them and could send false values. So that network has to be closed, and this system can't do that for you.
- **The first visit to a drive is trusted.** If somebody is already in the network at that moment, the wrong certificate is remembered. Giving its fingerprint before closes that.
- **Racks and vibration sensors** are read over plain HTTP, unless HTTPS and an account are set.
- **No outside person has attacked it yet.**

[Compared with OWASP and other standards](standards.md)
