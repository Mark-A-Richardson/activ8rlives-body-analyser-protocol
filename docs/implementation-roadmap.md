# Clean-room implementation roadmap

No replacement client is included yet. This document defines the intended
scope for a future original implementation.

## Design goals

- Communicate directly with the scale using platform BLE APIs.
- Operate entirely on-device without accounts or cloud services.
- Collect the minimum profile data required by the scale.
- Explain which decoded fields are verified and which are experimental.
- Request Apple Health access only when the user enables it.
- Store no analytics, advertising identifiers, or remote telemetry.
- Remain useful if this repository or its maintainers disappear.

## Proposed components

```mermaid
flowchart LR
    S["Body Analyser scale"] -->|"FFF4 notifications"| B["BLE transport"]
    P["Local user profile"] --> E["Profile-frame encoder"]
    E -->|"FFF1 write"| B
    B --> D["Defensive packet decoder"]
    D --> R["Local measurement review"]
    R -->|"Explicit user approval"| H["Apple Health"]
```

## Milestones

### 1. Protocol test library

- Encode profile frames from explicit typed inputs.
- Calculate the XOR checksum.
- Decode 16-byte measurement frames defensively.
- Preserve unknown bytes.
- Use only synthetic test vectors or packet data whose contributor approved
  publication.

### 2. BLE client

- Scan for `FFF0` rather than trusting the generic device name alone.
- Connect without system pairing.
- Discover `FFF1` and `FFF4`.
- Subscribe before writing the profile.
- Handle wake, timeout, disconnect, and retry cleanly.
- Never probe unknown characteristics with arbitrary writes.

### 3. Local measurement experience

- Show the raw weight and experimental composition values before saving.
- Let the user reject a reading.
- Record source, timestamp, and decoder version locally.
- Avoid creating duplicates after reconnects.

### 4. Apple Health integration

- Use only HealthKit types supported by the current platform.
- Ask separately for each read/write permission that is genuinely needed.
- Write weight only until composition fields are independently confirmed.
- Clearly distinguish measured, scale-derived, and locally derived values.
- Do not require Apple Health for basic local operation.

### 5. Release readiness

- Validate on multiple scales and iOS versions.
- Add accessibility and unit tests.
- Document privacy behaviour in plain language.
- Obtain an independent legal and security review before public distribution.

## Out of scope

- Recreating the Activ8rlives user interface or branding.
- Connecting to or emulating former cloud services.
- Importing proprietary databases or application resources.
- Claiming medical-device status or diagnostic accuracy.
