# Activ8rlives Body Analyser protocol

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An independent, clean-room description of the Bluetooth Low Energy protocol
used by Activ8rlives Body Analyser scales.

> [!IMPORTANT]
> This repository contains no Activ8rlives application code, decompiled source,
> APK contents, resources, artwork, strings, or other proprietary software. It
> documents reproducible behaviour observed by communicating with physical
> hardware over Bluetooth.

## Why this project exists

The original companion app is no longer available for installation through the
UK iOS App Store, leaving otherwise functional scales without a supported way
to upload new readings. Aseptika Limited, the company associated with the
Activ8rlives product line, was [dissolved on 19 January
2026](https://find-and-update.company-information.service.gov.uk/company/06425174).

The scales themselves still work perfectly: they wake, advertise over BLE,
accept a user-profile packet, take a measurement, and return weight and
body-composition data. This project preserves interoperability with that legacy
hardware. Its goal is protocol documentation, not redistribution or recreation
of proprietary software or cloud services.

## Current status

The essential communication sequence has been reproduced on physical hardware:

1. Scan for the scale and connect.
2. Discover vendor service `FFF0`.
3. Subscribe to notifications on `FFF4`.
4. Write an eight-byte profile frame to `FFF1`.
5. Receive a 16-byte measurement notification beginning with `CF`.

Weight decoding has been checked against the scale display. The remaining
body-composition field names are plausible working interpretations and are
clearly labelled by confidence in the [protocol specification](docs/protocol.md).
Additional controlled captures are welcome.

## BLE quick reference

| Role | UUID | Properties |
| --- | --- | --- |
| Scale service | `FFF0` | Primary service |
| Phone to scale | `FFF1` | Write |
| Scale to phone | `FFF4` | Notify |

```mermaid
sequenceDiagram
    participant C as "Compatible client"
    participant S as "Body Analyser scale"
    S-->>C: Advertise while awake
    C->>S: Connect and discover FFF0
    C->>S: Subscribe to FFF4 notifications
    Note over S: Bluetooth indicator becomes solid
    C->>S: Write profile frame to FFF1
    Note over S: User stands barefoot and measurement stabilizes
    S-->>C: Notify FFF4 with CF measurement frame
    C->>S: Disconnect
```

## Documentation

- [Protocol specification](docs/protocol.md)
- [Reverse-engineering methodology](docs/methodology.md)
- [Sanitized capture and synthetic examples](captures/README.md)
- [Implementation roadmap](docs/implementation-roadmap.md)
- [Legal and clean-room notes](docs/legal.md)
- [Contribution rules](CONTRIBUTING.md)

## Future clean-room implementation

- [ ] Discover and connect to a compatible scale.
- [ ] Subscribe to `FFF4` before starting a measurement.
- [ ] Construct and send the `FFF1` profile packet.
- [ ] Decode and validate measurement packets.
- [ ] Confirm every body-composition field with controlled captures.
- [ ] Save supported measurements to Apple Health with explicit permission.
- [ ] Keep all processing local to the device.
- [ ] Require no account, analytics, subscription, or cloud service.
- [ ] Add replayable tests built only from synthetic or contributor-approved
      packet data.

## Repository structure

```text
.
├── captures/                    Sanitized observations and synthetic examples
├── docs/
│   ├── implementation-roadmap.md
│   ├── legal.md
│   ├── methodology.md
│   └── protocol.md
├── .github/                     Issue and pull-request templates
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

## Credits

- [Mark-A-Richardson](https://github.com/Mark-A-Richardson) — device access,
  BLE experimentation, packet capture, and hardware validation.
- Future contributors who provide independently captured observations and
  clean-room implementations.

## Legal

This is an independent community interoperability project. It is not affiliated
with, authorized by, sponsored by, or endorsed by Activ8rlives, Aseptika, or
their successors. Product and company names are used only to identify the
compatible hardware. See [the full legal notes](docs/legal.md).

This project is not a medical device and provides no medical advice. Do not use
experimental software as the sole basis for health or treatment decisions.

## License

Original material in this repository is available under the [MIT
License](LICENSE). The license covers this project's original documentation and
future original code; it grants no rights to third-party trademarks or
proprietary software.
