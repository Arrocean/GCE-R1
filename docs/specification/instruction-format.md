# Configuration Format

R1 has no runtime instruction format. Configuration consists of CTN operations, CTN2 constants or `DELAY` initial values, an ASN initial image, and a passive patch table. Registers may be written over a low-speed serial link during configuration, but nodes and routing are not reconfigured during execution.
