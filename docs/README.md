# GCE-R1 Documentation

This directory describes the frozen GCE-R1 hardware architecture, interface protocols, microarchitecture, electrical constraints, and verification plan.

## Reading Order

1. `architecture/overview.md`: system boundaries and node responsibilities;
2. `architecture/execution-model.md`: `φT/φX` two-phase execution semantics;
3. `specification/`: ternary, token, link, power, and timing interfaces;
4. `microarchitecture/`: CTN, ASN-C, controller, and I/O state machines;
5. `circuits/`: CELL-01 and basic transistor standard-cell constraints;
6. `verification-plan.md`: the acceptance order from CELL-01 to the complete machine.

In these documents, "frozen" means that the external architecture and interfaces are defined. It does not mean that the transistor-level topology, resistor values, PCB, or SPICE operating points have been validated.
