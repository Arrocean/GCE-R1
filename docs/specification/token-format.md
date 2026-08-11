# Token Format

The general token is `DATA[9:0]` and uses balanced ternary:

```text
X = sum(DATA[i] * 3^i), DATA[i] in {-1, 0, +1}
```

The numeric range is `-29524..+29524`. `DATA[9]` is an ordinary value trit, but is called the guard trit `G` in this document. ASN writes require `G=Z`; ASN reads always return `G=Z`.

Address tokens and value tokens are different types and must not be exchanged merely because they have the same physical width.
