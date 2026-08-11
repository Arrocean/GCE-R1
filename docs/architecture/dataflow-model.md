# Dataflow Model

GCE-R1 programs are static graphs rather than instruction sequences:

```text
Program = NodeConfig + PatchMap + InitialTokens + ASNImage
```

Each ordinary input port may have only one producer. Fan-out must pass explicitly through `FORK2`, conditional branching through `SWITCH`, and mutually exclusive branch convergence through `MERGE_EXCL`. Every feedback loop must contain at least one `DELAY`.

R1 can host at most three actors simultaneously, with each actor statically placed on one CTN. The toolchain rejects graphs that cannot be placed statically; CTNs are not reused at runtime.
