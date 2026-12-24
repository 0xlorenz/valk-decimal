# valk-decimal

Decimal numbers of any size for [Valk](https://valk-lang.dev): exact sums of money, database
`NUMERIC` values, and division with the rounding you choose. Purely written in Valk.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-decimal
```

## Example

```rust
use decimal

let price = decimal.parse("19.99") ! panic("Not a number")
let total = price * 3 + decimal.parse("4.95") !! // 64.92
let vat = (total * decimal.from_int(21, 2)).round(2) // 13.63
println("Total: %{total + vat}")                   // Total: 78.55

decimal.parse("0.1") !! + decimal.parse("0.2") !! == decimal.parse("0.3") !! // true
```

A `Decimal` is a whole number and a scale, the number of digits after the point: `19.99` is 1999
with scale 2. It is a struct, so it is copied by value, and one of up to 19 digits needs no
allocation. Longer ones keep their digits in an array and have no size limit.

- `decimal.parse(text)` reads `12.50`, `-0.001`, `+7`, `.5` and exponents such as `1.5e-3` from
  a `String`, `ByteBuffer`, or `&[u8]` without copying, and keeps the digits as written: `12.50`
  has scale 2. Use `parse_with_options` for bounded limits, digit grouping (`group_sep`), or
  whitespace trimming (`trim_whitespace`).
- `decimal.from_int(1999, 2)` is `19.99`, `decimal.from_uint(n)` takes a `u64`, and
  `decimal.from_float(0.1)` gives the shortest decimal that reads back as the float, `0.1`.
- `to_string()` writes every decimal and never an exponent (`1E+3` is written `1000`); a
  `Decimal` converts to `String` wherever one is expected. `to_fixed(2)` writes exactly two
  decimals, `format(options)` adds customizable thousands grouping / locale separators / `+` signs
  (`"1,234,567.89"`), `to_scientific()` writes normalized scientific notation (`1.2345e+3`),
  `to_engineering()` writes engineering notation with exponents divisible by 3 (`12.3456e+3`),
  `to_int()` and `to_uint()` cut the decimals off, and `to_float()` gives the nearest IEEE 754
  `f64` (including `+/-Infinity` on overflow).

## Arithmetic

`+`, `-` and `*` are exact, with a `Decimal` or an `int` on the right. A sum has the larger scale
of the two (`1.50 + 1` is `2.50`) and a product the sum of both (`1.5 * 1.25` is `1.875`).

Division needs a limit. `a / b` follows Python's `decimal` module: the exact quotient when it has
at most 28 significant digits (`1 / 4` is `0.25`), and otherwise rounded to 28 (`1 / 3` is
`0.3333333333333333333333333333`). Use `div_precision(other, precision, mode)` for any other
significant-digit limit, `div_round(other, scale, mode)` for a fixed number of decimals, and
`div_rem(other)` / `rem(other)` for exact truncating integer quotient and remainder:

```rust
let share = total.div_round(decimal.from_int(7), 2)                 // 9.27
let rounded_up = total.div_round(decimal.from_int(7), 2, .ceiling)  // 9.28
let pi_approx = decimal.from_int(355).div_precision(decimal.from_int(113), 12)
let q, r = decimal.parse("10.50") !!.div_rem(decimal.from_int(3))   // q = 3, r = 1.50
let on_tick = price.rem(decimal.from_int(5, 2)).is_zero()           // tick-size check
```

Dividing by zero or overflowing `i32` scale panics in the operator and convenience methods; for
untrusted inputs, use the checked non-panicking variants (`try_mul`, `try_div`, `try_div_round`,
`try_div_precision`, `try_div_rem`, `try_rem`, `try_pow`, `try_shift`, `try_round_sig`,
`try_round_multiple`, `try_clamp`), which return `Error.range` instead.

`round(scale, mode)` gives exactly `scale` decimals, padding with zeros when there are fewer;
`quantize(other, mode)` matches another value's scale; `round_sig(precision, mode)` rounds to
significant digits; `round_multiple(step, mode)` rounds to a tick/increment (e.g. `0.05`);
`truncate(scale)` cuts off what is past `scale`; `fract()` returns the fractional part; `floor()`
and `ceil()` round to whole integers; `trim()` drops trailing fractional zeros while `normalize()`
strips all trailing zeros; `shift(n)` multiplies by `10^n` in O(1).

Powers, roots, and transcendentals: `pow(n)` takes an integer exponent (`pow_round(n, scale, mode)`
avoids double-rounding on negative exponents); `pow_decimal(y, scale, mode)` supports fractional
exponents; `sqrt(scale, mode)`, `exp(scale, mode)`, `ln(scale, mode)`, and `log10(scale, mode)`
compute accurately rounded arbitrary-precision results for all seven rounding modes.

Aggregations & financial helpers: `decimal.sum(values)`, `decimal.avg(values)`,
`decimal.avg_round(values, scale, mode)`, `allocate(parts, scale)` (penny-exact equal split), and
`allocate_ratios(ratios, scale)` (largest-remainder proportional split). `abs()`, `neg()`,
`sign()`, `is_zero()`, `is_negative()`, `is_positive()`, `is_integer()`, `precision()`, `min()`,
`max()` and `clamp()` do what they say.

## Rounding

`decimal.Rounding` names the ways to drop digits; `half_even` is the default everywhere.

| Mode | `2.345` to 2 decimals | `-2.345` to 2 decimals |
|---|---|---|
| `half_even` (banker's) | `2.34` | `-2.34` |
| `half_up` | `2.35` | `-2.35` |
| `half_down` | `2.34` | `-2.34` |
| `down` (toward zero) | `2.34` | `-2.34` |
| `up` (away from zero) | `2.35` | `-2.35` |
| `floor` | `2.34` | `-2.35` |
| `ceiling` | `2.35` | `-2.34` |

## Comparing and map keys

Values compare by number, whatever their scales: `1.0 == 1.00`, and `<`, `>`, `<=`, `>=`,
`compare(other)` and `Array.sort()` work — including direct comparisons against `int` such as
`price > 0` or `total == 0`. Equal values hash equal, so a `Decimal` is a `HashMap` key where
`1.0` and `1.00` find the same entry.

## High-performance & zero-copy APIs

Alongside the ergonomic `String`-based API, `valk-decimal` provides safe, zero-copy,
buffer-reusing, streaming, and binary APIs for hot paths, parsers, and database drivers:

- **Zero-copy & bounded parsing**: `parse(slice)` / `parse_bytes(slice)`, `parse_prefix(slice)`
  (returns `(Decimal, bytes_consumed)` for CSV/SQL/protocol scanners), and `parse_with_options` /
  `parse_bytes_with_options` / `parse_prefix_with_options` with `ParseOptions { max_exponent,
  max_digits, group_sep, trim_whitespace }`.
- **Buffer-reusing & streaming formatting**: `formatted_length()` / `to_string_in(buf)` /
  `to_string_into(writer)`, `to_fixed_in(buf, decimals, mode)` / `to_fixed_into(writer, decimals,
  mode)`, `format(options)` / `format_in(buf, options)` / `format_into(writer, options)`,
  `scientific_length()` / `to_scientific_in(buf)` / `to_scientific_into(writer)`, and
  `engineering_length()` / `to_engineering_in(buf)` / `to_engineering_into(writer)`.
  Values up to 64 bytes write to any `io.Writer` via a stack buffer without heap allocation.
- **Binary, PostgreSQL `NUMERIC`, & raw-parts interop** (no ASCII round-trips for database drivers
  and binary codecs): `to_u64_coefficient()`, `limb_count()`, `limbs_in(buf)`, `to_limbs()`,
  `from_limbs(limbs, scale, negative)`; compact self-describing binary encoding via
  `binary_length()`, `to_bytes()`, `to_bytes_in(buf)`, `to_bytes_into(writer)`,
  `from_bytes(data)`, and `from_bytes_prefix(data)`; PostgreSQL binary `NUMERIC` wire format
  (OID 1700) via `pg_numeric_length()`, `to_pg_numeric()`, `to_pg_numeric_in(buf)`, and
  `from_pg_numeric(data)`.

```rust
let buf: [u8 x 64] = { 0... }
let n = price.to_fixed_in(buf, 2) !!
let parsed, used = decimal.parse_prefix("19.99,USD") !!
let raw = price.to_bytes()
let restored = decimal.from_bytes(raw) !!
```

## JSON

`valk.json` writes a `Decimal` as a string, which keeps every digit, and reads one from a string
or a number:

```rust
class Line {
    product: String
    price: decimal.Decimal
}

json.encode(Line { product: "Book", price: decimal.from_int(1299, 2) })
// {"product":"Book","price":"12.99"}
let line = json.decode_to[Line]("{\"product\":\"Pen\",\"price\":0.35}") ! panic("Invalid")
```

A JSON number reaches the `Decimal` through a float, so one with more than 15 significant digits
can lose some; send those as strings.

## Errors

`decimal.Error` with `syntax` (text or binary payload that is not a valid decimal) or `range` (an
exponent or digit count past `ParseOptions`, a scale outside `i32`, a float that is NaN or
infinite, division by zero in `try_*`, a value outside `to_int`/`to_uint`, the square root of a
negative number, a limb `>= 1_000_000_000`, or an output buffer that is too small), and a
`message`.

## Benchmarks

One million operations on prices with 2 decimals and rates with 4, against Python 3.14's
`decimal` module (its C implementation, `libmpdec`), on an AMD Ryzen 5 7600X. The Python numbers
include about 28 ns of loop overhead per operation. `make bench` runs both.

| Operation | valk-decimal | Python `decimal` |
|---|---|---|
| add | 7 ns | 70 ns |
| mul | 10 ns | 90 ns |
| `/` (28 digits) | 80 ns | 120 ns |
| `div_round` to 2 decimals / `/` + `quantize` | 11 ns | 200 ns |
| parse | 15 ns | 110 ns |
| to_string | 35 ns | 87 ns |
| add, 30 digits | 50 ns | 70 ns |
| mul, 30 digits | 77 ns | 96 ns |
| `/`, 30 digits | 260 ns | 128 ns |

Values beyond 19 digits keep their digits in an array, which costs an allocation per result.

## Not supported

NaN, infinities and negative zero (a negative result that rounds to zero is `0`); a context with
traps or flags; trigonometric functions.

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources,
`make docs` regenerates the API documentation and `make bench` runs the benchmarks.
`python3 tests/crosscheck.py` regenerates `tests/python-samples.txt`, about 12,000 random
operations answered by Python's `decimal` module; `COUNT=15000 SEED=2 python3 tests/crosscheck.py`
makes a larger set with other numbers.

## License

[MIT](LICENSE).
