# N3 inequality immediates in six predicate forms

**EXTERNAL** · Goggles N3 (`e3t_zv300`), firmware `01.00.0900` · 30 December 2026.
The [published observations][samples] cover 36 issues and 36 matched omissions.
A branch marker reports the predicate after each trial. Each input was tested
with the predicate initially clear and initially set. All omissions preserved
the seed. In all issued cases the path depended on the input and was the
same for both seeds.

| Normalized cells | Input with clear result | Inputs with set result |
|---|---:|---|
| `89D4 92E1` | 46 | −18, 14 |
| `89D5 10D6`, `89D5 11D7`, `89D5 12D2`, `89D5 13D5` | −51 | 13, 77 |
| `89D5 D1F8` | −1 | 63, 127 |

**REPLAY** · Let `h` and `t` be the two hexadecimal cells in listing order.
For these six forms, concatenate bit 0 of `h`, bits 15–14 of `t`, then
bits 7–4 of `t`. Sign-extend the resulting seven-bit constant. The marker
matches inequality between the input word and that constant in all 36
issued trials. Each of the seven other signed or unsigned interpretations
at widths four through seven disagrees with at least ten observations.

Two inputs distinguish the width and the sign independently. The field
`0x2e` in `89D4 92E1` would mean −18 at signed width six, but the predicate
was set for −18 and clear for 46. The field `0x7f` in `89D5 D1F8` gave a
clear result for −1 and a set result for 127.

To reproduce the comparison offline, run `python3 -B scripts/check_n3_4314.py`
in the [source snapshot][check]. The [sample table][samples] names the seed,
omission flag, input word and taken path for every row.

These observations cover the tested branch paths only. They leave upper
accumulator state, other flags, latency, parallel issue and G3 behavior open.

[samples]: https://github.com/MangoLambda/xc-dsp-toolbox/blob/168fdb5bdfa47b044ca59e036aa7164e3c58f459/findings/n3/predicate-samples.csv
[check]: https://github.com/MangoLambda/xc-dsp-toolbox/tree/168fdb5bdfa47b044ca59e036aa7164e3c58f459
