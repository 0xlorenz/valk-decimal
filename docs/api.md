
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
// Returns `value` as an unsigned integer divided by 10 to the power `scale`.
+ fn from_uint(value: u64, scale: i32 (0)) Decimal
// Reads a decimal from text: `"12.50"`, `"-0.001"`, `"+7"`, `".5"`, `"1.5e-3"`, `"2E6"`.
+ fn parse(text: String) Decimal !Error
// Zero-copy version of `parse` taking a byte slice (`&[u8]`, `String`, or `ByteBuffer`).
+ fn parse_bytes(text: local &[u8]) Decimal !Error
// Zero-copy version of `parse_with_options` taking a byte slice.
+ fn parse_bytes_with_options(text: local &[u8], options: ParseOptions) Decimal !Error
// Parses a decimal from the start of `text`, returning `(value, bytes_consumed)`.
+ fn parse_prefix(text: local &[u8]) (Decimal, uint) !Error
// Bounded version of `parse_prefix` enforcing `options.max_exponent` and `options.max_digits`.
+ fn parse_prefix_with_options(text: local &[u8], options: ParseOptions) (Decimal, uint) !Error
// Reads a decimal from text with custom `ParseOptions` limits.
+ fn parse_with_options(text: String, options: ParseOptions) Decimal !Error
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
    // Returns whether both are the same number, whatever their scales; backs `==`.
    + fn equals(other: Decimal) bool
    // Returns whether this value equals the integer `other`; backs `a == 0`.
    + fn equals_int(other: int) bool
    // Returns the largest integer value less than or equal to this value (`round(0, .floor)`).
    + fn floor() Decimal
    // Returns the exact byte length that `to_string()` writes, in O(1).
    + fn formatted_length() uint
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
    // Returns this value to the power `exponent`.
    + fn pow(exponent: int) Decimal
    // Returns the number of digits in the unscaled coefficient (1 for zero).
    + fn precision() uint
    // Returns the exact remainder of truncating division (`this - trunc(this / other) * other`).
    + fn rem(other: Decimal) Decimal
    // Returns the value with exactly `scale` decimals: rounded by `mode` when it has more, padded with zeros when it has fewer.
    + fn round(scale: i32 (0), mode: Rounding (Rounding.half_even)) Decimal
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
// Limits for bounded parsing via `parse_with_options`, `parse_bytes_with_options`, and `parse_prefix_with_options`.
+ struct ParseOptions {
    // Maximum total mantissa digits allowed, or `0` for unlimited (default `0`).
    + max_digits: uint
    // Maximum absolute exponent allowed in scientific notation (default `MAX_EXPONENT`).
    + max_exponent: uint
}
```
