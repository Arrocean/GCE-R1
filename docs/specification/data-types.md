# Data Types

R1 distinguishes ordinary 10-trit value tokens, 10-trit address tokens, and canonical condition tokens. The upper 8 trits of an address token must be Z, and the upper 9 trits of a condition token must be Z. The toolchain should reject direct mixing of these types during graph checks.
