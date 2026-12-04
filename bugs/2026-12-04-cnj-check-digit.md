Written: 2026-12-04T17:24:00-03:00.

# CNJ validation accepts a noncanonical check digit

The resolver normalizes an input to 20 digits, splits its fields, then validates
the complete number by checking whether the remainder modulo 97 is 1. That
remainder does not distinguish two check digits that differ by 97. For example,
the synthetic `0000047-01.2099.8.19.0001` passed validation even though the
check digit computed from the other fields is `98`. The same issue occurs for
`00` instead of `97` and `99` instead of `02`. As a result the client can query
DataJud with a different identifier instead of reporting invalid input.

Normalize as before, but compare the supplied two digits to the exact computed
value. Expose that computation separately so consumers can suggest a correction
without requiring the supplied check digit to be valid.
