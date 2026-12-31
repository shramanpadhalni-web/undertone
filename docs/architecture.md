# Architecture

![From a pump to the operations team](diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/architecture.html)

## Three decisions that shape everything

**1. The thinking happens in the building.** A fault doesn't wait for a network. The gateway finds it, shows it on a screen at the site and stores it. The cloud makes the picture of all sites, and nothing at a site depends on it.

**2. Connections only go outwards.** The plant network has no way out. The gateway opens every connection to the hub, and the hub has no address, no key and no code to reach a site. Whoever takes over the hub still can't touch a pump.

**3. Nothing counts as sent until it is stored.** The gateway deletes a message only after the hub has written it to the database and signed its answer.

## At the site

| Part | What it does |
|---|---|
| Reader | Asks all systems once a second. If their clocks are more than 30 seconds apart, one of them is stuck, and that is an error |
| Listener | Turns 8,192 vibration values into one number. The raw recording never leaves the building |
| Fault finder | Compares each value with what it should be. It keeps what it learned on disk, so a restart doesn't cost two hours |
| Screen | For the people on the spot. It works without the cloud |
| Outbox | One file for each message, written completely or not at all. Alarms leave first. If the disk is full, the oldest readings go, and alarms never |

The gateway sends less than a fifth of the bytes it reads, and a check makes sure of that.

### Five languages

| System | Language | How I treat it |
|---|---|---|
| Cooling loop | Modbus TCP | My own code, for reading only. There is no function for writing in it |
| Water of the building | BACnet/IP | My own code, for reading only. BACnet has no password and no encryption, so its network must be closed |
| Pump drives | OPC UA | Encrypted and signed, with name and password. The certificate is remembered at the first visit, or its fingerprint is given before. A different one is refused |
| Racks | Redfish | JSON over HTTP, or HTTPS with an account |
| Vibration | HTTP | Raw values |

For OPC UA I use a library, and that library could write. So here the protection has to come from the drives: they give the gateway an account that may only read.

To be sure that I didn't just understand myself, three programs by other people (pymodbus, bacpypes3 and asyncua) read the simulated plant in every check. They get the same values, and their attempts to write are refused.

## In the cloud

The hub is a small web service with PostgreSQL behind it. Any number of copies can run at the same time, and each copy can take any upload.

- **Each message is kept once.** Every message has a number from its gateway. If it is sent twice, the second one is ignored.
- **One table for each day.** Old days are removed at once, not row by row.
- **All of an upload or nothing.** If the database dies in the middle, the gateway sends again.
- **Silence is a signal.** If a site is not heard from, the hub says so.

It is plain PostgreSQL without extensions, because the managed ones in the three clouds differ in which extensions they allow.

## One program

Plant, gateway and hub are the same program, written in Rust, started in different roles. The image contains nothing else: no shell, no package manager, no root user. It is 12 MB to download.

The demo in the browser uses the same code for the plant and the detection, compiled to WebAssembly.
