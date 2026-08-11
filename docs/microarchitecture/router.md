# Patch Routing Board

The routing board is a passive static connection table with no electronic switching matrix. The toolchain is responsible for checking that sources do not drive multiple destinations, ordinary inputs do not have multiple producers, fan-out explicitly uses `FORK2`, and unused sources connect to `DISCARD`.
