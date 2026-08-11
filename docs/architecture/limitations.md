# Current Limitations

- CELL-01 Rev.A remains historical candidate circuitry, and Rev.B is also unvalidated; resistor values, transistor models, and operating points are not frozen;
- CELL-02, complete CTN0/CTN1/CTN2, the ASN-C PCB, and configuration-mapping tools are not implemented;
- the logic and timing descriptions do not replace SPICE and cannot prove threshold margin, temperature drift, load capability, or the transistor-count budget;
- R1 does not support dynamic scheduling, electronic crossbar switching, a modern operating system, a binary ISA, or an MHz-class target;
- 6000 transistors is the absolute limit, and the actual BOM must be updated after each module is completed.
