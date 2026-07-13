# Contributing

Contributions are welcome when they preserve the project’s clean-room boundary.

## Allowed contributions

- Independently captured BLE advertisements, GATT layouts, writes, and
  notifications from hardware you own or are authorized to test.
- Original analysis correlating controlled inputs with packet bytes.
- Original documentation, diagrams, tests, and compatible implementations.
- Public manufacturer or standards documentation linked rather than copied
  beyond what its license permits.

## Prohibited contributions

Do not submit:

- application packages, firmware, or extracted files;
- decompiled, disassembled, reconstructed, or translated proprietary code;
- copied application resources, strings, screenshots, icons, or artwork;
- secrets, API keys, access tokens, private endpoints, or user databases;
- another person’s health data or identifiers without informed permission; or
- claims presented as verified when they are only guesses.

If you have examined proprietary implementation material, do not use this
repository to reproduce it. Contribute only independently established,
reproducible observations and original expression.

## Protocol evidence

For a new or changed field interpretation, provide:

1. Device advertising name and UUIDs.
2. Capture tool and platform.
3. At least one sanitized packet, preferably three or more controlled samples.
4. The independently observed value used for correlation.
5. A confidence label: Verified, Observed, Working, or Unknown.
6. Privacy confirmation for all submitted data.

Use the protocol-observation issue template when possible.

## Pull requests

- Keep changes focused.
- Use your own words and original diagrams.
- Update confidence labels and known limitations.
- Confirm no proprietary or personal material is included.
- For future code, add tests based on synthetic or publication-approved data.

By contributing, you agree that your original contribution is licensed under
the repository’s MIT License and that you have the right to submit it.
