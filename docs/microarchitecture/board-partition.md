# Board Partition

Recommended hardware board order:

1. Power and reference board;
2. Single-trit receiver/driver standard-cell board;
3. Single-trit full-adder board;
4. CTN0 board;
5. CTN1 board;
6. CTN2 board;
7. ASN-C memory board;
8. System control/clock board;
9. I/O observation panel;
10. Passive patch-routing backplane.

The first revision should prefer SOT-23 surface-mount devices; TO-92 is for early standard cells only. Each board input should reshape `φT/φX` and provide supply decoupling, reference ground, and adequate ground return paths.
