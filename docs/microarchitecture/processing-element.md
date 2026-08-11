# Processing Nodes

CTN0, CTN1, and CTN2 are fixed-capability nodes whose operations do not change at runtime. Each general port consists of an input holding, an output holding, and independent `VALID/READY` control.

CTN1 is the only requester of ASN-C. After CTN1 enters `WAIT_RESP`, it does not accept another set of memory operands, avoiding transaction arbitration and response-owner registers in the first revision.
