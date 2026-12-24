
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

### DIV_PRECISION

Significant digits of a quotient from `/`.

### MAX_EXPONENT

The largest exponent `parse` accepts by default, either way: `1e1000000` reads, `1e1000001`
does not.

## Enums for 'main'

```js
// How a result drops the digits that do not fit: in `round`, `div_round`, `sqrt` and `to_fixed`.
+ enum Rounding { half_even, half_up, half_down, down, up, floor, ceiling }
```

### Rounding

How a result drops the digits that do not fit: in `round`, `div_round`, `sqrt` and `to_fixed`.

- `half_even`: to the nearest, a tie to the even neighbour (banker's rounding).
- `half_up`: to the nearest, a tie away from zero.
- `half_down`: to the nearest, a tie toward zero.
- `down`: toward zero.
- `up`: away from zero.
- `floor`: toward negative infinity.
- `ceiling`: toward positive infinity.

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

### avg

Returns the arithmetic mean of `values` using `/` (`DIV_PRECISION` significant digits).

Throws `range` when `values` is empty.

### avg_round

Returns the arithmetic mean of `values` with `scale` decimals, rounded by `mode` in a single
rounding step.

Throws `range` when `values` is empty.

### from_bytes

Decodes a `Decimal` produced by `to_bytes`, `to_bytes_in`, or `to_bytes_into`.

Throws `syntax` if the buffer is empty, malformed, truncated, or has trailing bytes, and
`range` if any limb is `>= 1_000_000_000`.

### from_bytes_prefix

Decodes a `Decimal` from the start of `data`, returning `(value, bytes_consumed)`.

Validates lengths before allocating to prevent memory amplification on untrusted inputs.

### from_float

Returns the shortest decimal that reads back as `value`: `from_float(0.1)` is `0.1`, not
the `0.1000000000000000055511151231257827` the float holds exactly.

Throws `range` for NaN and the infinities.

### from_int

Returns `value` divided by 10 to the power `scale`: `from_int(1999, 2)` is `19.99`.

### from_limbs

Constructs a `Decimal` from unsigned base-1e9 limbs (least-significant first), a `scale`, and
a `negative` flag.

Useful for database `NUMERIC` drivers and binary serializers to construct values without string
formatting or parsing. Trailing high zero limbs are stripped automatically, and coefficients
that fit a `u64` use the inline zero-allocation representation. Throws `range` if any limb is
`>= 1_000_000_000`.

### from_pg_numeric

Decodes a PostgreSQL binary `NUMERIC` wire payload into a `Decimal`.

Preserves exact value and display scale (`dscale`). Throws `syntax` for truncated, malformed,
or trailing-byte payloads, and `range` for `NaN`, `+/-Infinity`, or digits `>= 10000`.

### from_uint

Returns `value` as an unsigned integer divided by 10 to the power `scale`.

### parse

Reads a decimal from text: `"12.50"`, `"-0.001"`, `"+7"`, `".5"`, `"1.5e-3"`, `"2E6"`.

Accepts `String`, `ByteBuffer`, or `&[u8]` without copying. The value keeps the digits as
written, so `"12.50"` has scale 2. No spaces or thousands separators by default (use
`parse_with_options` to enable them). Throws `syntax` for anything else, and `range` for an
exponent beyond `MAX_EXPONENT` or a scale outside `i32`.

### parse_bytes

Zero-copy version of `parse` taking a byte slice (`&[u8]`, `String`, or `ByteBuffer`).

### parse_bytes_with_options

Zero-copy version of `parse_with_options` taking a byte slice.

### parse_prefix

Parses a decimal from the start of `text`, returning `(value, bytes_consumed)`.

Stops before any non-numeric suffix (and does not consume a trailing `e`/`E` unless digits
follow it, so `"2em"` parses `2` and consumes 1 byte). Throws `syntax` if `text` does not start
with a decimal number, and `range` for an out-of-range exponent or scale.

### parse_prefix_with_options

Bounded version of `parse_prefix` enforcing `options`.

### parse_with_options

Reads a decimal from text with custom `ParseOptions` limits and formatting rules.

### sum

Returns the exact sum of `values` (`0` when empty).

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

### Decimal

A decimal number of any size: a whole number of any length and a scale, the number of digits
after the point.

`1.50` has the coefficient 150 and the scale 2. Adding, subtracting and multiplying are
exact, and keep the scale: `1.50 + 1` is `2.50`, `1.5 * 1.25` is `1.875`. Dividing needs a
limit: `a / b` gives the exact quotient when it has at most 28 significant digits and
rounds to 28 otherwise, while `a.div_round(b, 2)` gives it with two decimals.

A struct: a value up to 20 digits takes no allocation, longer ones keep their digits in an
array. Values compare by number, so `1.0 == 1.00`, and equal values hash equal for map keys.
The zero value of the struct is `0`.

#### scale

The number of digits after the point. Negative for a value such as `1E+3` (`1000` with
scale -3), which only `/` and `parse` make.

#### abs

Returns the value without its sign.

#### add

Returns `this + other`; backs `a + b`. Exact, with the larger scale of the two.

#### add_int

Returns `this + other`; backs `a + 5`.

#### allocate

Splits this value into `parts` shares at `scale` decimals whose exact sum equals
`this.round(scale)` (Fowler's Money Pattern). Remainder units go to the first shares.

Throws `range` if `parts == 0`.

#### allocate_ratios

Splits this value proportionally according to `ratios` at `scale` decimals whose exact sum
equals `this.round(scale)` (largest-remainder / Hamilton method).

Throws `range` if `ratios` is empty, any ratio is negative, or the sum of ratios is zero.

#### binary_length

Returns the exact byte length of the compact binary encoding produced by `to_bytes`, in O(1).

#### ceil

Returns the smallest integer value greater than or equal to this value (`round(0, .ceiling)`).

#### clamp

Returns the value clamped to the inclusive range `minimum` .. `maximum`.

Panics if `minimum > maximum`; use `try_clamp` to get an error instead.

#### compare

Returns -1, 0 or 1 when this value is below, equal to or above `other`.

#### div

Returns `this / other`; backs `a / b`.

The quotient is exact when it has at most 28 significant digits, with as few decimals as
the scales allow (`1 / 4` is `0.25`, `1.00 / 2` is `0.50`); otherwise it is rounded
`half_even` to 28 significant digits (`1 / 3` is `0.3333333333333333333333333333`). These
are the rules of Python's `decimal` module. Use `div_round` for a quotient with a fixed
number of decimals, or `div_precision` for another significant-digit limit. Dividing by
zero panics, as it does for integers; use `try_div` to get an error instead.

#### div_int

Returns `this / other`; backs `a / 3`. See `div`.

#### div_precision

Returns `this / other` with up to `precision` significant digits, rounded by `mode`.

The quotient is exact when it fits within `precision` significant digits; otherwise it is
rounded by `mode`. Panics when `other` is zero, `precision` is 0, or the scale overflows;
use `try_div_precision` to get an error instead.

#### div_rem

Returns the exact integer quotient (truncated toward zero) and remainder `(q, r)` such
that `this == q * other + r` and `|r| < |other|`.

The quotient has scale 0; the remainder has the larger scale of `this` and `other` and the
sign of `this` (or zero). Dividing by zero panics; use `try_div_rem` to get an error.

#### div_round

Returns `this / other` with `scale` decimals, rounded by `mode`.

`decimal.parse("10").div_round(decimal.parse("3"), 2)` is `3.33`. Dividing by zero panics;
use `try_div_round` to get an error instead.

#### engineering_length

Returns the exact byte length that `to_engineering()` writes, in O(1).

#### equals

Returns whether both are the same number, whatever their scales; backs `==`.

#### equals_int

Returns whether this value equals the integer `other`; backs `a == 0`.

#### exp

Returns `e^this` with `scale` decimals, rounded by `mode`.

Throws `range` if `this` is too large (`exp(this) > 10^MAX_EXPONENT`).

#### floor

Returns the largest integer value less than or equal to this value (`round(0, .floor)`).

#### format

Formats the value with grouping separators, custom decimal separator, optional fixed
decimal places, and optional `'+'` sign according to `options`.

Defaults to comma thousands grouping (`1234567.89` -> `"1,234,567.89"`).

#### format_in

Zero-allocation version of `format` writing directly into `out`, returning bytes written.

Throws `range` if `options.decimals > i32.$max` or `out` is too small.

#### format_into

Writes `format(options)` to `out` and returns the bytes written.

#### formatted_length

Returns the exact byte length that `to_string()` writes, in O(1).

#### fract

Returns the fractional part of this value (`this - this.truncate(0)`).

`12.345` gives `0.345`, `-12.345` gives `-0.345`, `12.00` gives `0.00`, `1E+3` gives `0`.

#### from_json_value_auto

Reads a Decimal from a JSON string or number, for valk.json's `to_type` and `decode_to`.

A JSON number arrives as an `int` or a float, so one with more than 15 significant digits
can lose some on the way; send those as strings. Throws `.missing` for any other value.

#### gt

Backs `>`.

#### gt_int

Backs `a > 0`.

#### hash

Returns a hash that is the same for equal values, `1.0` and `1.00` too; backs map keys.

#### is_integer

Returns true when the value has no non-zero fractional digits (`12`, `12.00`, `0.0`).

#### is_negative

Returns true when the value is below zero.

#### is_positive

Returns true when the value is strictly above zero.

#### is_zero

Returns true for zero, at any scale.

#### limb_count

Returns the number of base-1e9 limbs needed to represent this value's unsigned coefficient
(`0` for zero, `1..3` for inline `u64` values).

#### limbs_in

Writes the unsigned coefficient's base-1e9 limbs (least-significant first) into `out` and
returns the count written, with zero heap allocations.

Throws `range` if `out.length < this.limb_count()`.

#### ln

Returns the natural logarithm `ln(this)` with `scale` decimals, rounded by `mode`.

Throws `range` when `this <= 0`.

#### log10

Returns the base-10 logarithm `log10(this)` with `scale` decimals, rounded by `mode`.

Exact powers of 10 return exact results (`log10(1000)` is `3`). Throws `range` when
`this <= 0`.

#### lt

Backs `<`.

#### lt_int

Backs `a < 0`.

#### max

Returns the larger of `this` and `other`.

#### min

Returns the smaller of `this` and `other`.

#### mul

Returns `this * other`; backs `a * b`. Exact: the scale is the sum of both scales.

#### mul_int

Returns `this * other`; backs `a * 3`.

#### neg

Returns the value with the opposite sign.

#### normalize

Strips all trailing zeros from the coefficient, including before the decimal point:
`1.500` gives `1.5`, `100.00` gives `1E+2` (scale -2), `0.00` gives `0` (scale 0).

Stops stripping if reducing the scale further would underflow `i32.$min`.

#### pg_numeric_length

Returns the exact byte length of this value's PostgreSQL binary `NUMERIC` wire encoding.

Throws `range` if scale exceeds `16383`, weight overflows `i16`, or digit groups exceed `32767`.

#### pow

Returns this value to the power `exponent`.

A positive exponent is exact: `1.5` to the power 3 is `3.375`. A negative one divides 1 by the
power with `/`, so it rounds to 28 significant digits; zero to a negative power panics as
a division by zero. Any value to the power 0 is `1`. Use `try_pow` to get an error instead
of panicking.

#### pow_decimal

Returns `this` raised to decimal `exponent` (`this^exponent`) with `scale` decimals,
rounded by `mode`.

Integer exponents use exact integer exponentiation; `0.5` uses exact `sqrt`; general
positive bases with fractional exponents compute `exp(exponent * ln(this))`. Throws
`range` on zero to a negative power, negative base with non-integer exponent, or overflow.

#### pow_round

Returns `this` raised to integer `exponent` with `scale` decimals, rounded by `mode` in a
single rounding step (avoiding double-rounding on negative exponents).

Throws `range` on zero to a negative power or scale/exponent overflow.

#### precision

Returns the number of digits in the unscaled coefficient (1 for zero).

#### quantize

Rounds or pads this value to match `other.scale`, using `mode` (`round(other.scale, mode)`).

`decimal.parse("12.345").quantize(decimal.parse("0.01"))` gives `12.34`.

#### rem

Returns the exact remainder of truncating division (`this - trunc(this / other) * other`).

Useful for tick-size and lot-size checks: `price.rem(tick).is_zero()`. Dividing by zero
panics; use `try_rem` to get an error instead.

#### round

Returns the value with exactly `scale` decimals: rounded by `mode` when it has more,
padded with zeros when it has fewer.

`2.345` rounds to `2.34` with `round(2)` (half_even) and to `2.35` with
`round(2, .half_up)`; `2.5` becomes `2.50`. A negative scale rounds to tens, hundreds, ...

#### round_multiple

Rounds this value to the nearest multiple of `step` using `mode` in a single rounding.

Useful for tick-size or cash-increment rounding (`price.round_multiple(d("0.05"))`).
Panics if `step <= 0` or scale overflows; use `try_round_multiple` for an error instead.

#### round_sig

Returns the value rounded to `precision` significant digits using `mode`.

Values with at most `precision` digits are returned unchanged. Panics if `precision == 0`
or the resulting scale overflows `i32`; use `try_round_sig` to get an error instead.

#### scientific_length

Returns the exact byte length that `to_scientific()` writes, in O(1).

#### shift

Returns the value multiplied by `10^n` in O(1) by adjusting the scale.

Positive `n` shifts left (multiplies by `10^n`); negative `n` shifts right (divides by
`10^-n`). Panics if the resulting scale overflows `i32`; use `try_shift` to get an error.

#### sign

Returns -1, 0 or 1 for a value below, at or above zero.

#### sqrt

Returns the square root with `scale` decimals, rounded by `mode`.

Throws `range` for a negative value.

#### sub

Returns `this - other`; backs `a - b`. Exact, with the larger scale of the two.

#### sub_int

Returns `this - other`; backs `a - 5`.

#### to_bytes

Encodes the value (exact coefficient, scale, and sign) into a compact binary representation.

#### to_bytes_in

Zero-allocation version of `to_bytes` writing directly into `out`, returning bytes written.

Throws `range` if `out.length < this.binary_length()`.

#### to_bytes_into

Writes the compact binary encoding to `out` and returns the bytes written.

#### to_engineering

Returns the value in engineering notation (exponent always a multiple of 3):
`12345.6` gives `"12.3456e+3"`, `0.00015` gives `"150e-6"`, `0` gives `"0e+0"`.

#### to_engineering_in

Zero-allocation version of `to_engineering` writing into `out`, returning bytes written.

Throws `range` if `out.length < this.engineering_length()`.

#### to_engineering_into

Writes `to_engineering()` to `out` and returns the bytes written.

#### to_fixed

Returns the value as text with exactly `decimals` decimals, rounded by `mode`:
`to_fixed(2)` gives `19.99`, `3.00` or `0.10`.

#### to_fixed_in

Buffer-reusing version of `to_fixed`, writing directly into `out` and returning bytes
written. Throws `range` if `decimals > i32.$max` or `out` is too small.

#### to_fixed_into

Writes `to_fixed(decimals, mode)` to `out` and returns the bytes written.

#### to_float

Returns the nearest `f64` (IEEE 754 round-to-nearest-even), returning `+/-Infinity` on
overflow and `0.0` / `-0.0` on underflow.

#### to_int

Returns the whole part as an integer, the decimals cut off: `-12.9` gives `-12`.

Throws `range` when it does not fit an `int`.

#### to_json_string

Returns `to_string()`: valk.json writes a Decimal as a JSON string, which keeps every
digit.

#### to_limbs

Returns a fresh `Array[u32]` holding the unsigned coefficient's base-1e9 limbs
(least-significant first; empty for zero).

#### to_pg_numeric

Encodes this value into the PostgreSQL binary `NUMERIC` wire format.

Throws `range` if scale exceeds `16383`, weight overflows `i16`, or digit groups exceed `32767`.

#### to_pg_numeric_in

Zero-allocation version of `to_pg_numeric` writing directly into `out` and returning bytes
written. Throws `range` if the value exceeds PostgreSQL `NUMERIC` bounds or `out` is too small.

#### to_scientific

Returns the value in normalized scientific notation, preserving exact scale and digits:
`1234.50` gives `"1.23450e+3"`, `-0.0015` gives `"-1.5e-3"`, `1e1000000` gives
`"1e+1000000"`. Safe to use on extreme exponents without expanding zeros.

#### to_scientific_in

Zero-allocation version of `to_scientific` writing into `out`, returning bytes written.

Throws `range` if `out.length < this.scientific_length()`.

#### to_scientific_into

Writes `to_scientific()` to `out` and returns the bytes written.

#### to_string

Returns the value as text with all its decimals: `12.50`, `-0.001`, `1000`.

Never an exponent: a value with a negative scale gets its zeros written out. For values
with very large exponents, prefer `to_scientific()`.

#### to_string_in

Zero-allocation version of `to_string` writing directly into `out`, returning bytes written.

Throws `range` if `out.length < this.formatted_length()`.

#### to_string_into

Writes `to_string()` to `out` and returns the bytes written.

A `ByteBuffer` is written directly; small values (up to 64 bytes) are formatted in a stack
buffer before a single write to any other `io.Writer`.

#### to_u64_coefficient

Returns the unsigned unscaled coefficient as a `u64` when it fits, avoiding limb conversion.

Combine with `scale` and `is_negative()` for zero-allocation database or binary encoding.
Throws `range` when the coefficient exceeds `u64.$max`.

#### to_uint

Returns the whole part as an unsigned integer, the decimals cut off: `12.9` gives `12`.

Throws `range` when the value is negative or its whole part does not fit a `u64`.

#### trim

Returns the value without the zeros at the end of its decimals: `1.500` gives `1.5`,
`2.00` gives `2`. Whole numbers are not changed.

#### truncate

Returns the value with at most `scale` decimals, the rest cut off (rounded toward zero).

Unlike `round`, a value with fewer decimals is returned as it is.

#### try_clamp

Non-panicking version of `clamp`. Throws `range` if `minimum > maximum`.

#### try_div

Non-panicking version of `div`. Throws `range` on division by zero or scale overflow.

#### try_div_precision

Non-panicking version of `div_precision`. Throws `range` on division by zero, invalid
precision (`0`), or scale overflow.

#### try_div_rem

Non-panicking version of `div_rem`. Throws `range` on division by zero.

#### try_div_round

Non-panicking version of `div_round`. Throws `range` on division by zero.

#### try_mul

Returns `this * other`, throwing `range` if the resulting scale overflows `i32`.

#### try_pow

Non-panicking version of `pow`. Throws `range` on zero to a negative power, scale overflow,
or an exponent whose result exceeds representable scale bounds.

#### try_rem

Non-panicking version of `rem`. Throws `range` on division by zero.

#### try_round_multiple

Non-panicking version of `round_multiple`. Throws `range` if `step <= 0` or scale overflows.

#### try_round_sig

Non-panicking version of `round_sig`. Throws `range` if `precision == 0` or the resulting
scale overflows `i32`.

#### try_shift

Non-panicking version of `shift`. Throws `range` if the resulting scale overflows `i32`.

```js
// Thrown when a value cannot become a `Decimal`, an operation's result cannot be represented, or a `Decimal` cannot be converted or written into a target type or buffer.
+ union Error {
    syntax(String)
    range(String)

    + get message: String
    + fn to_string() String
}
```

### Error

Thrown when a value cannot become a `Decimal`, an operation's result cannot be represented, or
a `Decimal` cannot be converted or written into a target type or buffer.

- `syntax(message)`: the text or binary payload is not a valid decimal.
- `range(message)`: the number or output does not fit: an exponent or digit count past
  `ParseOptions`, a scale outside `i32`, a float that is NaN or infinite, division by zero in
  `try_*` methods, a value outside integer range in `to_int`/`to_uint`, the square root of a
  negative number, a limb `>= 1_000_000_000`, or an output buffer that is too small.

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

### FormatOptions

Options for human-readable formatted output via `format`, `format_in`, and `format_into`.

#### decimal_sep

Decimal point separator byte (default `'.'`).

#### decimals

Number of decimal places, or `null` to keep the value's current scale (default `null`).

#### group_size

Digits per integer group when `thousands_sep != 0`; `0` disables grouping (default `3`).

#### rounding

Rounding mode used when `decimals` is set (default `half_even`).

#### show_plus

Prefix strictly positive values with `'+'` (default `false`).

#### thousands_sep

Thousands grouping separator byte, or `0` for no grouping (default `','`).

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

### ParseOptions

Limits and options for `parse_with_options`, `parse_bytes_with_options`, and
`parse_prefix_with_options`.

#### group_sep

Optional digit grouping separator byte (such as `'_'` or `','`), or `0` to disallow
grouping separators (default `0`).

#### max_digits

Maximum total mantissa digits allowed, or `0` for unlimited (default `0`).

#### max_exponent

Maximum absolute exponent allowed in scientific notation (default `MAX_EXPONENT`).

#### trim_whitespace

Skip leading (and for full-string parses, trailing) ASCII whitespace (default `false`).
