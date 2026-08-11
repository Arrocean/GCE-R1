# BJT Inverter Standard Cell

The candidate inverter uses an NPN common-emitter stage, a collector pull-up resistor, and a base bleed resistor. It is used only for binary `0/+5 V` control logic and does not directly treat `0 V` as the sole internal encoding of ternary Z.

Every resistor or transistor-model change requires rechecking low-level saturation, level recovery time, input loading, and phase edges. CELL-01 `TRIT_RX`, DTL gates, and latches depend on this type of recovery stage, but external-interface acceptance is based on ternary voltage windows.
