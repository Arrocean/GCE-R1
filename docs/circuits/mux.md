# Selection and Interlock

R1 does not use a runtime electronic crossbar. The two `SWITCH` destinations are implemented by CTN2 binary control logic and two pending states; the static patch board provides point-to-point wiring only.

Any logic that could enable P/N output branches simultaneously must add interlocking and current limiting. When `OE=0`, the ternary output returns to Z; invalid P/N states must be detectable and latched as `TRIT_STATE_ERROR`.
