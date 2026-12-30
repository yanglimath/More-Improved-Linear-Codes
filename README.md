# More Improved Linear Codes

This repository provides generator matrix data for 58 strictly new improved linear codes over GF(2), GF(3), GF(4), GF(5), and GF(9).

`generator_matrices_58_codes.txt` contains generator matrices for 58 linear codes (48 over GF(2), 4 over GF(3), 1 over GF(4) with w^2 + w + 1 = 0, 2 over GF(5), and 3 over GF(9) with w^2 - w - 1 = 0) improving the lower bounds in [G2026]. Each entry has header `#### No. i  [n, k, >=d]_q  vs  [n, k, d_table]_q`, where `>=d` is our lower bound and `d_table` is the lower bound in [G2026].

We are continuously updating these records. Feel free to contact us for discussion at yanglimath@163.com.

## Update Log

- **v1.1 (2026-12-30)**: Added 21 strictly new improved linear codes (14 over GF(2), 4 over GF(3), 1 over GF(4), and 2 over GF(5); entries sorted by `(q, n, k)`: `No. 9` `[162, 32, >=49]_2`, `No. 10` `[163, 31, >=51]_2`, `No. 11` `[163, 32, >=50]_2`, `No. 12` `[164, 32, >=51]_2`, `No. 17` `[173, 47, >=43]_2`, `No. 19` `[174, 48, >=43]_2`, `No. 20` `[174, 54, >=39]_2`, `No. 21` `[175, 54, >=40]_2`, `No. 22` `[175, 55, >=39]_2`, `No. 23` `[176, 55, >=40]_2`, `No. 43` `[234, 14, >=105]_2`, `No. 44` `[235, 14, >=106]_2`, `No. 45` `[238, 14, >=107]_2`, `No. 47` `[239, 14, >=108]_2`, `No. 49` `[114, 14, >=58]_3`, `No. 50` `[115, 14, >=59]_3`, `No. 51` `[116, 14, >=60]_3`, `No. 52` `[178, 13, >=99]_3`, `No. 53` `[58, 10, >=33]_4`, `No. 54` `[46, 9, >=27]_5`, `No. 55` `[80, 9, >=52]_5`), bringing the total to 58 codes (`generator_matrices_58_codes.txt`).
- **v1.0 (2026-12-30)**: Initial release of 37 strictly new improved linear codes (34 over GF(2) and 3 over GF(9)) improving the lower bounds in [G2026] (`generator_matrices_37_codes.txt`).

## References

- [G2026] M. Grassl, *"Bounds on the minimum distance of linear codes and quantum codes,"* online database, http://www.codetables.de, accessed Dec. 30, 2026.
