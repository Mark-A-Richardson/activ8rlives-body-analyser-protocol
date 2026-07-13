# Protocol specification

This document describes a working interpretation of the Activ8rlives Body
Analyser BLE protocol based on direct interaction with physical hardware.

## Evidence labels

| Label | Meaning |
| --- | --- |
| **Verified** | Reproduced on physical hardware and checked against an external observation such as the scale display. |
| **Observed** | Present in a BLE scan or packet capture, but its purpose is not fully established. |
| **Working** | Produces plausible results and is suitable for further testing, but needs controlled independent confirmation. |
| **Unknown** | Captured but not interpreted. |

## Peripheral identification

Observed advertising names include:

- `Electronic Scale`
- `Electronic Scales BH`

Names alone are not unique. A compatible client should also require the `FFF0`
service before treating a peripheral as one of these scales.

The scale wakes when tapped or stood upon. iOS may describe it as unsupported
in the system Bluetooth settings because applications communicate with it
directly through BLE; conventional system pairing is not required.

## UUID reference

Bluetooth SIG base UUID expansion is shown for the 16-bit vendor UUIDs.

| UUID | Full UUID | Role | Status |
| --- | --- | --- | --- |
| `180A` | `0000180A-0000-1000-8000-00805F9B34FB` | Device Information service | Observed |
| `FFF0` | `0000FFF0-0000-1000-8000-00805F9B34FB` | Scale protocol service | Verified |
| `FFF1` | `0000FFF1-0000-1000-8000-00805F9B34FB` | Profile/command write | Verified |
| `FFF4` | `0000FFF4-0000-1000-8000-00805F9B34FB` | Measurement notifications | Verified |
| `49535343-FE7D-4AE5-8FA9-9FAFD205E455` | same | Additional vendor service | Observed; not required by the working flow |
| `49535343-6DAA-4D02-ABF6-19569ACA69FE` | same | Additional vendor characteristic | Observed; purpose unknown |
| `49535343-ACA3-481C-91EC-D85E28A60318` | same | Additional vendor notification characteristic | Observed; purpose unknown |

## Connection procedure

1. Wake the scale.
2. Scan for a peripheral advertising `FFF0`.
3. Connect and discover its services and characteristics.
4. Enable notifications on `FFF4`. On tested hardware this changes the
   Bluetooth indicator from flashing to solid.
5. Write a valid profile packet to `FFF1` as hexadecimal bytes, not as an ASCII
   string.
6. Stand barefoot on all electrodes and remain still until the measurement
   stabilizes.
7. Receive a notification on `FFF4`.
8. Disconnect or disable notifications after recording the result. The tested
   scale powers down after the BLE connection ends or times out.

Subscribing to `FFF4` is necessary but does not by itself cause measurement data
to be transmitted. The profile write is also required.

## Profile packet: phone to scale

The working profile packet is eight bytes long:

```text
FE 01 SS 00 HH AA UU CC
```

| Offset | Symbol | Description | Status |
| ---: | --- | --- | --- |
| 0 | `FE` | Frame marker | Verified |
| 1 | `01` | Profile command | Verified |
| 2 | `SS` | Sex selector: `01` male; `00` female | Working; male value hardware-tested |
| 3 | `00` | Reserved/unknown | Observed |
| 4 | `HH` | Height in whole centimetres | Working; correlated with a known test input |
| 5 | `AA` | Age in whole years | Working; correlated with a known test input |
| 6 | `UU` | Display units: `01` kg, `02` lb, `04` stone | Working; stone value hardware-tested |
| 7 | `CC` | XOR checksum of bytes 1 through 6 | Working and verified for the tested frame |

The profile values appear to influence the body-composition calculation. Height
is represented by one unsigned byte, so clients should reject values outside
the representable range rather than wrapping them.

### Profile checksum

The current checksum rule is:

```text
CC = byte[1] XOR byte[2] XOR byte[3] XOR byte[4]
     XOR byte[5] XOR byte[6]
```

The frame marker at byte 0 is not included.

Constructed example for a male profile, 180 cm, age 40, stone display:

```text
FE 01 01 00 B4 28 04 98
```

Checksum calculation:

```text
01 XOR 01 XOR 00 XOR B4 XOR 28 XOR 04 = 98
```

This is a synthetic worked example, not a published personal capture. More
hardware-tested profile combinations are needed to establish boundary behaviour
and independently confirm all unit and sex values.

## Measurement packet: scale to phone

The tested scale returned a single 16-byte notification:

```text
CF ?? ?? ?? WW WW FF FF BB MM MM VV HH HH ?? ??
```

Multi-byte numeric fields use big-endian byte order.

| Offsets | Symbol | Working interpretation | Decode | Status |
| ---: | --- | --- | --- | --- |
| 0 | `CF` | Measurement frame marker | Must equal `0xCF` | Verified |
| 1–3 | `??` | Unknown metadata | Preserve for analysis | Unknown |
| 4–5 | `WW WW` | Weight | `u16_be / 10` kilograms | Verified against the scale display |
| 6–7 | `FF FF` | Body fat | `u16_be / 10` percent | Working |
| 8 | `BB` | Bone mass | `u8 / 10` kilograms | Working |
| 9–10 | `MM MM` | Muscle | `u16_be / 10` percent | Working |
| 11 | `VV` | Visceral-fat rating | unsigned integer | Working |
| 12–13 | `HH HH` | Body water | `u16_be / 10` percent | Working |
| 14–15 | `??` | Unknown trailer | Preserve for analysis | Unknown |

The body-composition labels produce physiologically plausible values from the
observed frame, but they have not yet been independently verified against a
second trusted display or across controlled profiles. Implementations should
expose this uncertainty and retain raw packets during development.

### Synthetic decoding example

The following packet is constructed for documentation and testing; it is not a
raw personal-health capture:

```text
CF 00 00 00 02 E3 00 FE 20 01 91 07 02 2C 00 00
```

It decodes under the working interpretation as:

| Field | Calculation | Result |
| --- | --- | ---: |
| Weight | `0x02E3 / 10` | 73.9 kg |
| Body fat | `0x00FE / 10` | 25.4% |
| Bone mass | `0x20 / 10` | 3.2 kg |
| Muscle | `0x0191 / 10` | 40.1% |
| Visceral fat | `0x07` | 7 |
| Water | `0x022C / 10` | 55.6% |

No checksum rule has yet been established for the measurement trailer.

## Parser recommendations

A defensive decoder should:

1. Require at least 16 bytes.
2. Require the `CF` marker.
3. Decode known integers as unsigned big-endian values.
4. Reject values outside reasonable configured ranges.
5. Keep the original bytes alongside decoded values during development.
6. Treat unknown bytes as opaque and avoid inventing semantics.
7. Mark body-composition fields experimental until independently confirmed.

## Known limitations

- Validated against one physical scale and one observed firmware family.
- Only one profile combination has completed the full controlled flow.
- The male and stone selectors are tested; other selector values need direct
  hardware validation.
- Weight decoding is externally verified; other field labels remain working
  interpretations.
- Bytes 1–3 and 14–15 of the measurement frame are unknown.
- Measurement-frame integrity/checksum behaviour is unknown.
- Maximum packet timing, reconnect behaviour, and multi-user concurrency have
  not been characterized.
- No promise is made that visually identical scales use the same firmware.
