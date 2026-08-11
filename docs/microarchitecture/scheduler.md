# Scheduling Boundary

R1 has no dynamic hardware scheduler. Local node `FULL/READY` conditions are the only execution eligibility; the system controller provides only phases, reset, error freeze, and debug scanning. The graph compiler rejects programs that need actor reuse or rewrites them during configuration.
