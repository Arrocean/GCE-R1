# Design Traceability Matrix

| Frozen design topic | Repository location | Current evidence |
|---|---|---|
| Ternary levels and P/N rails | `docs/specification/ternary-representation.md`, `docs/microarchitecture/register-cell.md` | Interface specification |
| 10-trit token | `docs/specification/token-format.md` | Data format |
| VALID/READY | `docs/specification/routing-protocol.md`, `docs/specification/control-signals.md` | Protocol specification |
| φT/φX | `docs/specification/timing.md`, `docs/architecture/execution-model.md` | Timing constraints |
| CTN0 | `docs/microarchitecture/alu.md` | Operation semantics |
| CTN1 | `docs/microarchitecture/ctn1.md` | Conversion and memory semantics |
| CTN2 | `docs/microarchitecture/ctn2.md` | Flow-control actor semantics |
| ASN-C | `docs/microarchitecture/asn-c.md` | State machine and status codes |
| System control | `docs/microarchitecture/system-controller.md` | Startup, watchdog, and error freeze |
| CELL-01 | `circuits/spice/cells/cell01_revA/`, `circuits/spice/cells/cell01_revB/` | Rev.A history; Rev.B TX/interlock candidate, testbench, and `.meas` checklist |
| 6000-transistor budget | `docs/specification/power-and-budget.md` | Target budget and release gate |
| Hardware acceptance | `docs/verification-plan.md`, `verification/` | Stages and exit conditions |
