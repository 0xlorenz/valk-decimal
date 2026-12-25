# valk-decimal

Exact, arbitrary-precision decimal arithmetic in pure Valk — stack-allocated fast paths for money, 7 rounding modes, PostgreSQL `NUMERIC` interop, and zero OS dependencies.

**[Examples](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md) · [Benchmarks](bench/)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-decimal
```

## Quick start

```rust
use decimal

let price = decimal.parse("19.99") ! panic("Not a number")
let total = price * 3 + decimal.parse("4.95") !!             // 64.92
let vat = (total * decimal.from_int(21, 2)).round(2)         // 13.63
println("Total: %{total + vat}")                             // Total: 78.55

decimal.parse("0.1") !! + decimal.parse("0.2") !! == decimal.parse("0.3") !! // true

let share = total.div_round(decimal.from_int(7), 2)          // 9.27
let up = total.div_round(decimal.from_int(7), 2, .ceiling)   // 9.28
let q, r = decimal.parse("10.50") !!.div_rem(decimal.from_int(3)) // q = 3, r = 1.50
```

## Highlights

- **Zero-allocation fast path** — Value-type `Decimal` struct keeps up to 19 digits inline on the stack with no heap allocation, scaling seamlessly to arbitrary precision beyond that.
- **Exact arithmetic & 7 rounding modes** — Exact `+`, `-`, `*`, 28-digit `/` (plus `div_round`, `div_precision`, `div_rem`, `rem`), `round`, `quantize`, `round_sig`, `round_multiple`, `truncate`, `trim`, `normalize`, `shift`, and all 7 `Rounding` modes (`half_even` default).
- **Non-panicking checked operations** — `try_mul`, `try_div`, `try_div_round`, `try_div_precision`, `try_div_rem`, `try_rem`, `try_pow`, `try_shift`, `try_round_sig`, `try_round_multiple`, and `try_clamp` return `Error.range` for untrusted input.
- **Financial & scientific math** — `sum`, `avg`, `avg_round`, penny-exact `allocate` / `allocate_ratios`, `pow`, `pow_round`, `pow_decimal`, `sqrt`, `exp`, `ln`, and `log10`.
- **Scale-independent comparison & hashing** — `1.0 == 1.00`, direct `int` comparisons (`price > 0`), `Array.sort()`, and equal hashes so `Decimal` works directly as a `HashMap` key.
- **JSON, binary & PostgreSQL `NUMERIC`** — Native `valk.json` serialization, self-describing compact binary codecs (`to_bytes`/`from_bytes`), raw base-10⁹ limbs, and PostgreSQL OID 1700 wire format (`to_pg_numeric`/`from_pg_numeric`).
- **Faster than Python's C `libmpdec`** — `7 ns` add, `10 ns` mul, `11 ns` `div_round`, and `15 ns` parse for typical 2–4 decimal prices.

<details>
<summary><strong>Ergonomic vs. zero-copy & binary APIs</strong></summary>

`valk-decimal` pairs convenient `String` helpers with allocation-free formatting, prefix parsing, and binary codecs:

| Task | Ergonomic API | Zero-Copy / Binary API |
| :--- | :--- | :--- |
| Parsing | `parse(s)`, `from_int`, `from_uint`, `from_float` | `parse(slice)` / `parse_bytes(slice)`, `parse_prefix(slice)`, `parse*_with_options(s, opts)` |
| Formatting | `to_string()`, `to_fixed(n)`, `format(opts)`, `to_scientific()`, `to_engineering()` | `to_string_in`/`_into`, `to_fixed_in`/`_into`, `format_in`/`_into`, `to_scientific_in`/`_into`, `to_engineering_in`/`_into` |
| Binary & DB interop | `to_string()` / `parse()` | `to_bytes`/`to_bytes_in`/`to_bytes_into`/`from_bytes`/`from_bytes_prefix`, `to_pg_numeric`/`to_pg_numeric_in`/`from_pg_numeric`, `to_limbs`/`limbs_in`/`from_limbs`/`to_u64_coefficient` |

```rust
let buf: [u8 x 64] = { 0... }
let n = price.to_fixed_in(buf, 2) !!
let parsed, used = decimal.parse_prefix("19.99,USD") !!
let raw = price.to_bytes()
let restored = decimal.from_bytes(raw) !!
```

Values up to 64 bytes stream to any `io.Writer` via a stack buffer without heap allocation.

</details>

<details>
<summary><strong>Rounding modes, JSON, errors & benchmarks</strong></summary>

**Rounding modes** (`decimal.Rounding`, default `half_even`):

| Mode | `2.345` -> 2 dp | `-2.345` -> 2 dp |
| :--- | :--- | :--- |
| `half_even` (banker's) | `2.34` | `-2.34` |
| `half_up` | `2.35` | `-2.35` |
| `half_down` | `2.34` | `-2.34` |
| `down` (toward zero) | `2.34` | `-2.34` |
| `up` (away from zero) | `2.35` | `-2.35` |
| `floor` | `2.34` | `-2.35` |
| `ceiling` | `2.35` | `-2.34` |

- **JSON**: `valk.json` encodes `Decimal` as a string (preserving exact digits) and decodes from a string or number (note: JSON numbers pass through `f64`, so >15 significant digits should be sent as strings).
- **Errors & limits**: `decimal.Error` has `.syntax` and `.range` variants (plus `message`). `ParseOptions` bounds `max_exponent`, `max_digits`, `group_sep`, and `trim_whitespace`. NaN, infinities, negative zero, context traps/flags, and trig functions are not supported.
- **Benchmarks** (`make bench`, 1M ops on 2–4 dp values vs Python 3.14 `decimal` / `libmpdec`, AMD Ryzen 5 7600X; Python includes ~28 ns loop overhead):

| Operation | `valk-decimal` | Python `decimal` |
| :--- | ---: | ---: |
| `add` | 7 ns | 70 ns |
| `mul` | 10 ns | 90 ns |
| `/` (28 digits) | 80 ns | 120 ns |
| `div_round` (2 dp) / `/` + `quantize` | 11 ns | 200 ns |
| `parse` | 15 ns | 110 ns |
| `to_string` | 35 ns | 87 ns |
| `add` / `mul` / `/` (30 digits) | 50 / 77 / 260 ns | 70 / 96 / 128 ns |

</details>

## Development

```sh
make test     # Run the test suite
make example  # Build and run the example
make lint     # Lint with --deny-warnings
make docs     # Regenerate docs/api.md and docs/api-full.md
make bench    # Run Valk and Python decimal benchmarks
```

`python3 tests/crosscheck.py` regenerates `tests/python-samples.txt` (~12,000 operations checked against Python's `decimal`; customize with `COUNT=15000 SEED=2`).

## License

[MIT](LICENSE).
