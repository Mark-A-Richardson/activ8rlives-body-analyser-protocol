# Legal and clean-room notes

This page describes project policy, not legal advice.

## Independent interoperability project

This repository is an independent community effort to document communication
with lawfully owned legacy hardware. It is not affiliated with, authorized by,
sponsored by, or endorsed by Activ8rlives, Aseptika Limited, or any successor or
rights holder.

Names such as “Activ8rlives,” “Aseptika,” and “Body Analyser” are used solely to
identify the hardware to which the interoperability information applies. All
trademarks remain the property of their respective owners. The MIT License does
not grant trademark rights.

## Material intentionally excluded

The project does not distribute proprietary applications, firmware, cloud
services, copyrighted application content, decompiled source, extracted
resources, credentials, or encryption keys. Contributions containing such
material will be removed.

Protocol descriptions, tables, diagrams, and future code must be independently
written from reproducible hardware observations. Similarity that is technically
necessary for interoperability—such as UUIDs, packet markers, and numeric wire
formats—is documented as factual interface information.

## No circumvention or service access

The project is intended to communicate locally with a scale owned or authorized
by the user. It does not attempt to access former vendor accounts, bypass access
controls, impersonate cloud services, or obtain other users’ information.

## Health and safety

This project is not a medical device and is not intended to diagnose, prevent,
monitor, predict, treat, or alleviate disease. Consumer body-composition values
are estimates and may be inaccurate. Experimental software must not be used as
the sole basis for medical, medication, dietary, or treatment decisions.

## Privacy

BLE captures may encode age, sex, height, weight, and body-composition values.
Contributors must remove identifiers and should use synthetic examples unless
they explicitly intend to publish their own data. Never publish another
person’s health information without informed permission.

## No warranty

The repository is provided under the terms of the MIT License, without warranty.
Users are responsible for complying with laws applicable in their jurisdiction
and for evaluating any software they build from this information.
