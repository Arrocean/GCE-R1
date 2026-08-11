# Configuration and Startup

Configuration is loaded only during the `CONFIG` phase:

1. Fixed OP values for CTN0/CTN1/CTN2;
2. CTN2 `STATE_INIT` or `CONST_REG`;
3. The initial 9-row ASN-C image;
4. The passive patch connection table;
5. The panel input sequence and expected cycle trace.

Configuration checks must reject multiple drivers, multiple producers, unconnected sources, feedback loops without `DELAY`, invalid address types, and OP values outside a node's capability set. Nodes and routing must not be reconfigured after entering `RUN`.
