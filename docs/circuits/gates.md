# DTL Gate Standard Cell

CELL-01 Rev.A uses a diode input network and an NPN recovery stage to form a candidate `AND2`. The values of the input diodes, series recovery diode, base bleed, and two inverter stages still require adjustment against actual device models.

Gate verification must include exhaustive input combinations, floating-input behavior, output loading, power-up state, and control-signal low-to-high/high-to-low transitions. Unvalidated gates must not be copied directly into CTN or ASN-C.
