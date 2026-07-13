# Reverse-engineering methodology

This project uses black-box, interoperability-focused observation of owned
hardware. The public evidence consists of BLE discovery results, controlled
writes, notifications, visible scale behaviour, and independently written
analysis.

## Clean-room boundary

The repository must not contain or quote:

- APK, IPA, or other application packages;
- decompiled, disassembled, or reconstructed application source;
- application resources, strings, icons, screenshots, or artwork;
- extracted firmware or proprietary libraries;
- credentials, API keys, cloud traffic, or private user data; or
- code translated from proprietary software.

Contributors should describe behaviour in their own words and support protocol
claims with reproducible hardware observations. See [CONTRIBUTING.md](../CONTRIBUTING.md).

## Observation process

### 1. Establish that the hardware is alive

The scale remained usable as a conventional scale and advertised over BLE when
woken. iOS displayed a generic scale name but did not support conventional
pairing through system settings.

### 2. Eliminate ordinary compatibility paths

Several actively maintained consumer scale applications were unable to detect
or use the peripheral. This suggested that the device did not expose the
standard Bluetooth Weight Scale Service and required a vendor-specific flow.

### 3. Enumerate GATT services

A generic BLE inspection tool connected to the peripheral and discovered:

- standard Device Information service `180A`;
- vendor service `FFF0`, containing `FFF1` and `FFF4`; and
- an additional 128-bit vendor service whose purpose remains unknown.

Characteristic properties identified `FFF1` as writable and `FFF4` as
notifiable.

### 4. Test subscription behaviour

Enabling notifications on `FFF4` changed the scale's Bluetooth indicator from
flashing to solid. No measurement notification arrived from subscription alone,
demonstrating that connection state and application readiness were separate.

### 5. Test a controlled profile write

An eight-byte candidate frame was written to `FFF1` after subscribing to
`FFF4`. Its bytes correlated with the profile values used for the test. The
scale accepted the write, completed a measurement, and emitted a 16-byte `CF`
notification.

### 6. Correlate packet fields

The two bytes at offsets 4–5 decoded as a big-endian value divided by ten and
matched the weight shown by the scale. Other fields produced plausible values
for the categories historically associated with body-composition scales, but
those labels remain working interpretations until confirmed through controlled
variation or another independent display.

## Evidence standards

New field claims should ideally include:

1. At least three captures with one controlled input varied at a time.
2. The value visible on the scale or another independent reference.
3. Device advertising name and discovered UUIDs.
4. Tool and operating-system versions.
5. Raw relevant bytes, with identifiers and personal health data sanitized.
6. A statement separating observation from inference.

## Recommended next experiments

- Repeat measurements while keeping profile inputs constant to find stable and
  variable bytes.
- Change only the unit selector and compare profile acceptance and response.
- Test a second consenting adult profile to distinguish sex, height, and age
  effects without publishing identifying health data.
- Compare same-session readings against any surviving trusted display of the
  original metrics.
- Check whether bytes 14–15 change predictably or validate frame integrity.
- Test a second physical scale to identify firmware variants.
