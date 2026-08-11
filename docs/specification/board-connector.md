# Board Interconnect

Each general link uses a 12-conductor connection: 10 ternary DATA lines, one source-to-destination `VALID`, and one destination-to-source `READY`. The connector should provide additional ground conductors and mechanical keying; `VALID` and `READY` must not share uncontrolled LED return paths with data lines.

Route data lines as a group close to reference ground, and keep clock and LED returns away from comparator threshold reference ground. Whether to use 100--330 ohm output damping resistors depends on measured backplane waveforms and must not be hard-coded as an architectural requirement before measurement.
