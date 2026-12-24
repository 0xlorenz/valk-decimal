
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Significant digits of a quotient from `/`.
+ value DIV_PRECISION (28)
// The largest exponent `parse` accepts by default, either way: `1e1000000` reads, `1e1000001` does not.
+ value MAX_EXPONENT (1_000_000)
```

## Enums for 'main'

```js
// How a result drops the digits that do not fit: in `round`, `div_round`, `sqrt` and `to_fixed`.
+ enum Rounding { half_even, half_up, half_down, down, up, floor, ceiling }
```

## Functions for 'main'

```js
// Returns the arithmetic mean of `values` using `/` (`DIV_PRECISION` significant digits).
+ fn avg(values: local &[Decimal]) Decimal !Error
// Returns the arithmetic mean of `values` with `scale` decimals, rounded by `mode` in a single rounding step.
+ fn avg_round(values: local &[Decimal], scale: i32, mode: Rounding (Rounding.half_even)) Decimal !Error
// Decodes a `Decimal` produced by `to_bytes`, `to_bytes_in`, or `to_bytes_into`.
+ fn from_bytes(data: local &[u8]) Decimal !Error
// Decodes a `Decimal` from the start of `data`, returning `(value, bytes_consumed)`.
+ fn from_bytes_prefix(data: local &[u8]) (Decimal, uint) !Error
// Returns the shortest decimal that reads back as `value`: `from_float(0.1)` is `0.1`, not the `0.1000000000000000055511151231257827` the float holds exactly.
+ fn from_float(value: f64) Decimal !Error
// Returns `value` divided by 10 to the power `scale`: `from_int(1999, 2)` is `19.99`.
+ fn from_int(value: int, scale: i32 (0)) Decimal
// Constructs a `Decimal` from unsigned base-1e9 limbs (least-significant first), a `scale`, and a `negative` flag.
+ fn from_limbs(limbs: local &[u32], scale: i32 (0), negative: bool (false)) Decimal !Error
// Decodes a PostgreSQL binary `NUMERIC` wire payload into a `Decimal`.
+ fn from_pg_numeric(data: local &[u8]) Decimal !Error
// Returns `value` as an unsigned integer divided by 10 to the power `scale`.
+ fn from_uint(value: u64, scale: i32 (0)) Decimal
// Reads a decimal from text: `"12.50"`, `"-0.001"`, `"+7"`, `".5"`, `"1.5e-3"`, `"2E6"`.
+ fn parse(text: local &[u8]) Decimal !Error
// Zero-copy version of `parse` taking a byte slice (`&[u8]`, `String`, or `ByteBuffer`).
+ fn parse_bytes(text: local &[u8]) Decimal !Error
// Zero-copy version of `parse_with_options` taking a byte slice.
+ fn parse_bytes_with_options(text: local &[u8], options: ParseOptions) Decimal !Error
// Parses a decimal from the start of `text`, returning `(value, bytes_consumed)`.
+ fn parse_prefix(text: local &[u8]) (Decimal, uint) !Error
// Bounded version of `parse_prefix` enforcing `options`.
+ fn parse_prefix_with_options(text: local &[u8], options: ParseOptions) (Decimal, uint) !Error
// Reads a decimal from text with custom `ParseOptions` limits and formatting rules.
+ fn parse_with_options(text: local &[u8], options: ParseOptions) Decimal !Error
// Returns the exact sum of `values` (`0` when empty).
+ fn sum(values: local &[Decimal]) Decimal
```

## Classes for 'main'

```js
// A decimal number of any size: a whole number of any length and a scale, the number of digits after the point.
+ struct Decimal {
    // The number of digits after the point. Negative for a value such as `1E+3` (`1000` with scale -3), which only `/` and `parse` make.
    ~+ scale: i32

    // Returns the value without its sign.
    + fn abs() Decimal
    // Returns `this + other`; backs `a + b`. Exact, with the larger scale of the two.
    + fn add(other: Decimal) Decimal
    // Returns `this + other`; backs `a + 5`.
    + fn add_int(other: int) Decimal
    // Splits this value into `parts` shares at `scale` decimals whose exact sum equals `this.round(scale)` (Fowler's Money Pattern). Remainder units go to the first shares.
    + fn allocate(parts: uint, scale: i32 (2)) Array[Decimal] !Error
    // Splits this value proportionally according to `ratios` at `scale` decimals whose exact sum equals `this.round(scale)` (largest-remainder / Hamilton method).
    + fn allocate_ratios(ratios: local &[Decimal], scale: i32 (2)) Array[Decimal] !Error
    // Returns the exact byte length of the compact binary encoding produced by `to_bytes`, in O(1).
    + fn binary_length() uint
    // Returns the smallest integer value greater than or equal to this value (`round(0, .ceiling)`).
    + fn ceil() Decimal
    // Returns the value clamped to the inclusive range `minimum` .. `maximum`.
    + fn clamp(minimum: Decimal, maximum: Decimal) Decimal
    // Returns -1, 0 or 1 when this value is below, equal to or above `other`.
    + fn compare(other: Decimal) int
    // Returns `this / other`; backs `a / b`.
    + fn div(other: Decimal) Decimal
    // Returns `this / other`; backs `a / 3`. See `div`.
    + fn div_int(other: int) Decimal
    // Returns `this / other` with up to `precision` significant digits, rounded by `mode`.
    + fn div_precision(other: Decimal, precision: uint, mode: Rounding (Rounding.half_even)) Decimal
    // Returns the exact integer quotient (truncated toward zero) and remainder `(q, r)` such that `this == q * other + r` and `|r| < |other|`.
    + fn div_rem(other: Decimal) (Decimal, Decimal)
    // Returns `this / other` with `scale` decimals, rounded by `mode`.
    + fn div_round(other: Decimal, scale: i32, mode: Rounding (Rounding.half_even)) Decimal
    // Returns the exact byte length that `to_engineering()` writes, in O(1).
    + fn engineering_length() uint
    // Returns whether both are the same number, whatever their scales; backs `==`.
    + fn equals(other: Decimal) bool
    // Returns whether this value equals the integer `other`; backs `a == 0`.
    + fn equals_int(other: int) bool
    // Returns `e^this` with `scale` decimals, rounded by `mode`.
    + fn exp(scale: i32, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Returns the largest integer value less than or equal to this value (`round(0, .floor)`).
    + fn floor() Decimal
    // Formats the value with grouping separators, custom decimal separator, optional fixed decimal places, and optional `'+'` sign according to `options`.
    + fn format(options: FormatOptions (FormatOptions {})) String
    // Zero-allocation version of `format` writing directly into `out`, returning bytes written.
    + fn format_in(out: local mut &[u8], options: FormatOptions (FormatOptions {})) uint !Error
    // Writes `format(options)` to `out` and returns the bytes written.
    + fn format_into(out: Writer, options: FormatOptions (FormatOptions {})) uint !io:IoError
    // Returns the exact byte length that `to_string()` writes, in O(1).
    + fn formatted_length() uint
    // Returns the fractional part of this value (`this - this.truncate(0)`).
    + fn fract() Decimal
    // Reads a Decimal from a JSON string or number, for valk.json's `to_type` and `decode_to`.
    + static fn from_json_value_auto[X](value: X) Decimal !LookupError
    // Backs `>`.
    + fn gt(other: Decimal) bool
    // Backs `a > 0`.
    + fn gt_int(other: int) bool
    // Returns a hash that is the same for equal values, `1.0` and `1.00` too; backs map keys.
    + fn hash() uint
    // Returns true when the value has no non-zero fractional digits (`12`, `12.00`, `0.0`).
    + fn is_integer() bool
    // Returns true when the value is below zero.
    + fn is_negative() bool
    // Returns true when the value is strictly above zero.
    + fn is_positive() bool
    // Returns true for zero, at any scale.
    + fn is_zero() bool
    // Returns the number of base-1e9 limbs needed to represent this value's unsigned coefficient (`0` for zero, `1..3` for inline `u64` values).
    + fn limb_count() uint
    // Writes the unsigned coefficient's base-1e9 limbs (least-significant first) into `out` and returns the count written, with zero heap allocations.
    + fn limbs_in(out: local mut &[u32]) uint !Error
    // Returns the natural logarithm `ln(this)` with `scale` decimals, rounded by `mode`.
    + fn ln(scale: i32, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Returns the base-10 logarithm `log10(this)` with `scale` decimals, rounded by `mode`.
    + fn log10(scale: i32, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Backs `<`.
    + fn lt(other: Decimal) bool
    // Backs `a < 0`.
    + fn lt_int(other: int) bool
    // Returns the larger of `this` and `other`.
    + fn max(other: Decimal) Decimal
    // Returns the smaller of `this` and `other`.
    + fn min(other: Decimal) Decimal
    // Returns `this * other`; backs `a * b`. Exact: the scale is the sum of both scales.
    + fn mul(other: Decimal) Decimal
    // Returns `this * other`; backs `a * 3`.
    + fn mul_int(other: int) Decimal
    // Returns the value with the opposite sign.
    + fn neg() Decimal
    // Strips all trailing zeros from the coefficient, including before the decimal point: `1.500` gives `1.5`, `100.00` gives `1E+2` (scale -2), `0.00` gives `0` (scale 0).
    + fn normalize() Decimal
    // Returns the exact byte length of this value's PostgreSQL binary `NUMERIC` wire encoding.
    + fn pg_numeric_length() uint !Error
    // Returns this value to the power `exponent`.
    + fn pow(exponent: int) Decimal
    // Returns `this` raised to decimal `exponent` (`this^exponent`) with `scale` decimals, rounded by `mode`.
    + fn pow_decimal(exponent: Decimal, scale: i32, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Returns `this` raised to integer `exponent` with `scale` decimals, rounded by `mode` in a single rounding step (avoiding double-rounding on negative exponents).
    + fn pow_round(exponent: int, scale: i32, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Returns the number of digits in the unscaled coefficient (1 for zero).
    + fn precision() uint
    // Rounds or pads this value to match `other.scale`, using `mode` (`round(other.scale, mode)`).
    + fn quantize(other: Decimal, mode: Rounding (Rounding.half_even)) Decimal
    // Returns the exact remainder of truncating division (`this - trunc(this / other) * other`).
    + fn rem(other: Decimal) Decimal
    // Returns the value with exactly `scale` decimals: rounded by `mode` when it has more, padded with zeros when it has fewer.
    + fn round(scale: i32 (0), mode: Rounding (Rounding.half_even)) Decimal
    // Rounds this value to the nearest multiple of `step` using `mode` in a single rounding.
    + fn round_multiple(step: Decimal, mode: Rounding (Rounding.half_even)) Decimal
    // Returns the value rounded to `precision` significant digits using `mode`.
    + fn round_sig(precision: uint, mode: Rounding (Rounding.half_even)) Decimal
    // Returns the exact byte length that `to_scientific()` writes, in O(1).
    + fn scientific_length() uint
    // Returns the value multiplied by `10^n` in O(1) by adjusting the scale.
    + fn shift(n: i32) Decimal
    // Returns -1, 0 or 1 for a value below, at or above zero.
    + fn sign() int
    // Returns the square root with `scale` decimals, rounded by `mode`.
    + fn sqrt(scale: i32, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Returns `this - other`; backs `a - b`. Exact, with the larger scale of the two.
    + fn sub(other: Decimal) Decimal
    // Returns `this - other`; backs `a - 5`.
    + fn sub_int(other: int) Decimal
    // Encodes the value (exact coefficient, scale, and sign) into a compact binary representation.
    + fn to_bytes() String
    // Zero-allocation version of `to_bytes` writing directly into `out`, returning bytes written.
    + fn to_bytes_in(out: local mut &[u8]) uint !Error
    // Writes the compact binary encoding to `out` and returns the bytes written.
    + fn to_bytes_into(out: Writer) uint !io:IoError
    // Returns the value in engineering notation (exponent always a multiple of 3): `12345.6` gives `"12.3456e+3"`, `0.00015` gives `"150e-6"`, `0` gives `"0e+0"`.
    + fn to_engineering() String
    // Zero-allocation version of `to_engineering` writing into `out`, returning bytes written.
    + fn to_engineering_in(out: local mut &[u8]) uint !Error
    // Writes `to_engineering()` to `out` and returns the bytes written.
    + fn to_engineering_into(out: Writer) uint !io:IoError
    // Returns the value as text with exactly `decimals` decimals, rounded by `mode`: `to_fixed(2)` gives `19.99`, `3.00` or `0.10`.
    + fn to_fixed(decimals: uint, mode: Rounding (Rounding.half_even)) String
    // Buffer-reusing version of `to_fixed`, writing directly into `out` and returning bytes written. Throws `range` if `decimals > i32.$max` or `out` is too small.
    + fn to_fixed_in(out: local mut &[u8], decimals: uint, mode: Rounding (Rounding.half_even)) uint !Error
    // Writes `to_fixed(decimals, mode)` to `out` and returns the bytes written.
    + fn to_fixed_into(out: Writer, decimals: uint, mode: Rounding (Rounding.half_even)) uint !io:IoError
    // Returns the nearest `f64` (IEEE 754 round-to-nearest-even), returning `+/-Infinity` on overflow and `0.0` / `-0.0` on underflow.
    + fn to_float() f64
    // Returns the whole part as an integer, the decimals cut off: `-12.9` gives `-12`.
    + fn to_int() int !Error
    // Returns `to_string()`: valk.json writes a Decimal as a JSON string, which keeps every digit.
    + fn to_json_string() String
    // Returns a fresh `Array[u32]` holding the unsigned coefficient's base-1e9 limbs (least-significant first; empty for zero).
    + fn to_limbs() Array[u32]
    // Encodes this value into the PostgreSQL binary `NUMERIC` wire format.
    + fn to_pg_numeric() String !Error
    // Zero-allocation version of `to_pg_numeric` writing directly into `out` and returning bytes written. Throws `range` if the value exceeds PostgreSQL `NUMERIC` bounds or `out` is too small.
    + fn to_pg_numeric_in(out: local mut &[u8]) uint !Error
    // Returns the value in normalized scientific notation, preserving exact scale and digits: `1234.50` gives `"1.23450e+3"`, `-0.0015` gives `"-1.5e-3"`, `1e1000000` gives `"1e+1000000"`. Safe to use on extreme exponents without expanding zeros.
    + fn to_scientific() String
    // Zero-allocation version of `to_scientific` writing into `out`, returning bytes written.
    + fn to_scientific_in(out: local mut &[u8]) uint !Error
    // Writes `to_scientific()` to `out` and returns the bytes written.
    + fn to_scientific_into(out: Writer) uint !io:IoError
    // Returns the value as text with all its decimals: `12.50`, `-0.001`, `1000`.
    + fn to_string() String
    // Zero-allocation version of `to_string` writing directly into `out`, returning bytes written.
    + fn to_string_in(out: local mut &[u8]) uint !Error
    // Writes `to_string()` to `out` and returns the bytes written.
    + fn to_string_into(out: Writer) uint !io:IoError
    // Returns the unsigned unscaled coefficient as a `u64` when it fits, avoiding limb conversion.
    + fn to_u64_coefficient() u64 !Error
    // Returns the whole part as an unsigned integer, the decimals cut off: `12.9` gives `12`.
    + fn to_uint() u64 !Error
    // Returns the value without the zeros at the end of its decimals: `1.500` gives `1.5`, `2.00` gives `2`. Whole numbers are not changed.
    + fn trim() Decimal
    // Returns the value with at most `scale` decimals, the rest cut off (rounded toward zero).
    + fn truncate(scale: i32 (0)) Decimal
    // Non-panicking version of `clamp`. Throws `range` if `minimum > maximum`.
    + fn try_clamp(minimum: Decimal, maximum: Decimal) Decimal !Error
    // Non-panicking version of `div`. Throws `range` on division by zero or scale overflow.
    + fn try_div(other: Decimal) Decimal !Error
    // Non-panicking version of `div_precision`. Throws `range` on division by zero, invalid precision (`0`), or scale overflow.
    + fn try_div_precision(other: Decimal, precision: uint, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Non-panicking version of `div_rem`. Throws `range` on division by zero.
    + fn try_div_rem(other: Decimal) (Decimal, Decimal) !Error
    // Non-panicking version of `div_round`. Throws `range` on division by zero.
    + fn try_div_round(other: Decimal, scale: i32, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Returns `this * other`, throwing `range` if the resulting scale overflows `i32`.
    + fn try_mul(other: Decimal) Decimal !Error
    // Non-panicking version of `pow`. Throws `range` on zero to a negative power, scale overflow, or an exponent whose result exceeds representable scale bounds.
    + fn try_pow(exponent: int) Decimal !Error
    // Non-panicking version of `rem`. Throws `range` on division by zero.
    + fn try_rem(other: Decimal) Decimal !Error
    // Non-panicking version of `round_multiple`. Throws `range` if `step <= 0` or scale overflows.
    + fn try_round_multiple(step: Decimal, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Non-panicking version of `round_sig`. Throws `range` if `precision == 0` or the resulting scale overflows `i32`.
    + fn try_round_sig(precision: uint, mode: Rounding (Rounding.half_even)) Decimal !Error
    // Non-panicking version of `shift`. Throws `range` if the resulting scale overflows `i32`.
    + fn try_shift(n: i32) Decimal !Error
}
```

```js
// Thrown when a value cannot become a `Decimal`, an operation's result cannot be represented, or a `Decimal` cannot be converted or written into a target type or buffer.
+ union Error {
    syntax(String)
    range(String)

    + get message: String
    + fn to_string() String
}
```

```js
// Options for human-readable formatted output via `format`, `format_in`, and `format_into`.
+ struct FormatOptions {
    // Decimal point separator byte (default `'.'`).
    + decimal_sep: u8
    // Number of decimal places, or `null` to keep the value's current scale (default `null`).
    + decimals: ?uint
    // Digits per integer group when `thousands_sep != 0`; `0` disables grouping (default `3`).
    + group_size: uint
    // Rounding mode used when `decimals` is set (default `half_even`).
    + rounding: Rounding
    // Prefix strictly positive values with `'+'` (default `false`).
    + show_plus: bool
    // Thousands grouping separator byte, or `0` for no grouping (default `','`).
    + thousands_sep: u8
}
```

```js
// Limits and options for `parse_with_options`, `parse_bytes_with_options`, and `parse_prefix_with_options`.
+ struct ParseOptions {
    // Optional digit grouping separator byte (such as `'_'` or `','`), or `0` to disallow grouping separators (default `0`).
    + group_sep: u8
    // Maximum total mantissa digits allowed, or `0` for unlimited (default `0`).
    + max_digits: uint
    // Maximum absolute exponent allowed in scientific notation (default `MAX_EXPONENT`).
    + max_exponent: uint
    // Skip leading (and for full-string parses, trailing) ASCII whitespace (default `false`).
    + trim_whitespace: bool
}
```
