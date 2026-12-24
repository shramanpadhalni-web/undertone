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
| Send strange data | Nothing is read before the signature is checked. After that, the shape, the size and the dates are checked |
| Clear an alarm to hide a fault | Needs the token of the site |
| Put a false database in front of the hub | The certificate and the name of the database are checked. A test with a false one runs every time |
| Bring in a changed image | Production only starts what is signed and approved, with two different keys |
| Use a hole in a library | 285 packages are compared with the list of known holes in every check. The last run found none |

## Inside the container

The image contains one program and nothing else: no shell and no package manager. It runs without root, on a file system it can't write to, with all special rights taken away.

## What is not covered

- **BACnet and Modbus are open by design.** They have no encryption and, as used here, no sign-in. Whoever is inside the plant network can read them and could send false values. So that network has to be closed, and this system can't do that for you.
- **The first visit to a drive is trusted.** If somebody is already in the network at that moment, the wrong certificate is remembered.
- **Racks and vibration sensors** are read over plain HTTP in this version.
- **No outside person has attacked it yet.**
