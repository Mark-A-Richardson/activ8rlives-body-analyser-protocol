# Packet examples and capture guidance

Raw captures can contain device identifiers, profile attributes, and health
measurements. This repository therefore stores only sanitized observations and
clearly labelled synthetic examples. The original validating capture is not
published because it contains personal health data.

## Sanitized successful session

The following is an original summary of the relevant events from a successful
physical-hardware test. Repetitive service-discovery logging and personal packet
values have been removed.

```text
Connected
Discovered services: 180A, 49535343-FE7D-4AE5-8FA9-9FAFD205E455, FFF0
Discovered FFF0 characteristics: FFF4 (Notify), FFF1 (Write)
Enabled notifications on FFF4: success
Wrote 8-byte profile frame to FFF1: success
Received 16-byte value update on FFF4 beginning with CF
Disconnected after measurement
```

Visible hardware behaviour:

- Before notification subscription: Bluetooth icon flashed.
- After subscribing to `FFF4`: Bluetooth icon became solid.
- After the valid `FFF1` profile write and a barefoot measurement: the scale
  notified `FFF4` once with the completed record.

## Synthetic profile example

This constructed packet contains no contributor profile data:

```text
FE 01 01 00 B4 28 04 98
```

Under the working field map it represents a male profile, 180 cm, age 40, with
stone display units. `98` is the XOR of bytes 1 through 6.

## Synthetic measurement example

This constructed packet contains no real health measurement:

```text
CF 00 00 00 02 E3 00 FE 20 01 91 07 02 2C 00 00
```

See [the protocol specification](../docs/protocol.md#synthetic-decoding-example)
for its worked decoding.

## Contributing an observation

Please open a protocol-observation issue before committing capture material.
Include:

- scale advertising name;
- all discovered service and characteristic UUIDs;
- characteristic properties;
- whether subscribing changed the scale display;
- exact packet length and sanitized bytes;
- independently visible readings used for correlation; and
- which values are observed versus inferred.

Remove Bluetooth addresses, device identifiers, account details, dates of
birth, and any health data you do not explicitly intend to publish. Do not
submit proprietary application packages or material extracted from them.
