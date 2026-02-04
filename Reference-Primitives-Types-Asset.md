# Asset (`CryptoCore.Primitives.Asset`)

Compact, fixed-size **ASCII asset identifier** (e.g., `BTC`, `USDT`).

## Purpose

Use `Asset` to represent a currency/asset ticker in a way that is:

- **Canonical**: normalized to upper-case ASCII.
- **Fast**: parsing and equality checks are allocation-free; `ToString()` is cached.
- **Bounded**: hard maximum length prevents unbounded keys in caches/metrics.

## Data Contract (Invariants)

- **Character set**: ASCII only (`0x00..0x7F`).
- **Normalization**: letters are upper-cased.
- **Length**: `1..11` characters (`MAX_LENGTH = 11`).
- **Allowed characters**: `A-Z`, `0-9`, `_`, `-`, `.`, `/` (`IsAllowedAscii`).
- **Default value**: `default(Asset)` has `Length = 0` and should be treated as “unset/invalid” unless your subsystem explicitly uses it as a sentinel.

## Public Constants / Fields

| Member | Type | Description | Allowed / Range |
|---|---|---|---|
| `MAX_LENGTH` | `int` | Maximum allowed identifier length. | `11` |
| `USDT` | `Asset` | Predefined common asset. | Normalized (`USDT`) |
| `USD` | `Asset` | Predefined fiat ticker. | Normalized (`USD`) |
| `BTC` | `Asset` | Predefined common asset. | Normalized (`BTC`) |
| `ETH` | `Asset` | Predefined common asset. | Normalized (`ETH`) |
| `BNB` | `Asset` | Predefined common asset. | Normalized (`BNB`) |

## Public Properties

| Property | Type | Description | Allowed / Range |
|---|---|---|---|
| `Length` | `int` | Length of the identifier in bytes/chars. | `0..11` (for valid assets: `1..11`) |
| `AsciiBytes` | `ReadOnlySpan<byte>` | Underlying ASCII bytes (no trailing zeros). | Length = `Length`; bytes follow allowed character set |

## Public Methods

| Method | Description | Arguments (constraints) | Returns / Output |
|---|---|---|---|
| `ToString()` | Returns the normalized identifier. First call allocates; subsequent calls are served from an internal cache. | — | `string` (upper-case ASCII) |
| `Parse(string s)` | Parses and normalizes. Throws on invalid input. | `s`: non-empty; ASCII; length `1..11`; allowed characters | `Asset` |
| `TryParse(ReadOnlySpan<char> chars, out Asset asset)` | Parses and normalizes without allocations. | `chars`: non-empty; ASCII; length `1..11`; allowed characters | `bool` (success), `asset` (on success) |
| `FromAscii(ReadOnlySpan<byte> ascii)` | Parses and normalizes from ASCII bytes. Throws on invalid input. | `ascii`: non-empty; bytes `< 0x80`; length `1..11`; allowed characters | `Asset` |
| `TryFromAscii(ReadOnlySpan<byte> ascii, out Asset asset)` | Parses and normalizes from ASCII bytes. | `ascii`: same constraints as `FromAscii` | `bool`, `asset` |
| `CompareTo(Asset other)` | Lexicographic compare by normalized ASCII bytes. | `other`: any | `int` (`<0`, `0`, `>0`) |
| `Equals(Asset other)` | Value equality (length + bytes). | `other`: any | `bool` |
| `Equals(string? s)` | Equality to a string by parsing/normalizing the string. | `s`: must be parseable | `bool` |
| `Equals(object? obj)` | Object equality. | `obj`: must be `Asset` | `bool` |
| `GetHashCode()` | Stable hash (FNV-1a) over up to 11 bytes. | — | `int` |
| `Clone()` | Returns a by-value copy. | — | `Asset` |
| `IsAllowedAscii(byte b)` | Validates a single ASCII byte for use in an identifier. | `b`: ASCII byte | `bool` |

## Operators

| Operator | Description |
|---|---|
| `==`, `!=` | Value equality. |
| `<`, `>`, `<=`, `>=` | Lexicographic ordering. |
| `Asset == string`, `Asset != string` | Compares to a string by parsing/normalizing it. |

## Error Handling

- `Parse`/`FromAscii` throw `FormatException` if input is empty, too long, non-ASCII, or contains disallowed characters.
- Prefer `TryParse`/`TryFromAscii` on hot paths to avoid exceptions.

## Thread-Safety and Caching

- `ToString()` uses an internal `ConcurrentDictionary<Asset, string>` cache.
- Parsing uses an internal `ConcurrentDictionary<string, Asset>` for some warm entries; parsing itself is pure and allocation-free.

## Examples

### Parse and normalize

```csharp
using CryptoCore.Primitives;

var a1 = Asset.Parse("btc");   // normalized to "BTC"
var a2 = Asset.Parse("BTC");

Console.WriteLine(a1 == a2);   // True
Console.WriteLine(a1.Length);  // 3
```

### Allocation-free parsing on hot path

```csharp
ReadOnlySpan<char> input = "eth".AsSpan();
if (!Asset.TryParse(input, out var asset))
    throw new InvalidOperationException("Bad asset");

// asset is normalized: "ETH"
```

### Working with ASCII bytes

```csharp
ReadOnlySpan<byte> ascii = "usdt"u8;
var usdt = Asset.FromAscii(ascii); // "USDT"
```
