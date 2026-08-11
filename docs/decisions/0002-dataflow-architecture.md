# ADR 0002: Use Synchronous Elastic Dataflow

Status: Accepted

Nodes execute only when inputs are complete and outputs are available. The `φT/φX` two-phase protocol separates link transfer from node commit, allowing backpressure, single stepping, and frozen state; the controller does not schedule nodes individually.
