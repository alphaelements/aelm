# AELM Standard Library (`@aelm/stdlib`)

This directory ships with the AELM distribution and provides the baseline parts
that circuits can reference without any external library configuration. It is
also designed to be consumed as an example of a distributable AELM library
(see `en-Library-Publishing-Guide.md`).

## Contents

- `parts/passive.alib` — `Resistor`, `Capacitor`, `Inductor`
- `parts/semiconductor.alib` — `Diode`, `LED`, `Zener`, `NPN`, `PNP`, `NMOS`, `PMOS`
- `parts/ic.alib` — `OpAmp` and related
- `parts/power.alib` — `VCC`, ground flags
- `parts/connector.alib` — pin headers
- `themes/default.astyle` — default visual theme

Each `.alib` file declares its own `library {}` metadata block so it can be
used as a reference for third-party libraries.

## Licensing

Dual-licensed under either of:

- MIT License — `LICENSE-MIT` (or the top-level project's MIT license)
- Apache License, Version 2.0 — `LICENSE-APACHE`

at your option.

## Versioning

stdlib sub-libraries follow their own semver and are independent from the AELM
workspace version. They currently track `0.1.0`.
