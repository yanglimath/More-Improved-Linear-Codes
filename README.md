# More Improved Linear Codes

This repository provides generator matrix data for 37 strictly new improved linear codes over GF(2) and GF(9).

`generator_matrices_37_codes.txt` contains generator matrices for 37 linear codes (34 over GF(2) and 3 over GF(9), where GF(9) = GF(3)(w) with w^2 - w - 1 = 0) improving the lower bounds in [G2026]. Each entry has header `#### No. i  [n, k, >=d]_q  vs  [n, k, d_table]_q`, where `>=d` is our lower bound and `d_table` is the lower bound in [G2026].

We are continuously updating these records. Feel free to contact us for discussion at yanglimath@163.com.

## Update Log

- **v1.0 (2026-12-30)**: Initial release of 37 strictly new improved linear codes (34 over GF(2) and 3 over GF(9)) improving the lower bounds in [G2026] (`generator_matrices_37_codes.txt`).

## References

- [G2026] M. Grassl, *"Bounds on the minimum distance of linear codes and quantum codes,"* online database, http://www.codetables.de, accessed Dec. 30, 2026.
