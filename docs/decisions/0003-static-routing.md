# ADR 0003: Use Static Physical Routing

Status: Accepted

General links use passive patch connections and are not reconfigured during execution. Fan-out is expressed explicitly through CTN2 `FORK2`; the toolchain checks port uniqueness and unconnected sources during configuration.
