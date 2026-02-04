# Symbol (`CryptoCore.Primitives.Symbol`)

Trading symbol composed of:

- `BaseAsset` (left)
- `QuoteAsset` (right)
- `Exchange` (venue/market preset; may be `Exchange.None`)

`Symbol` supports parsing common exchange-native formats and provides canonical formatting with caching.

## Purpose

Use `Symbol` as the primary identifier for instruments in connectors, streaming, storage keys, and analytics:

- **Unambiguous**: pair + venue/preset are carried together.
- **Interoperable**: parses common forms from venues and a generic canonical form.
- **Efficient**: comparison is component-based; `ToString()` is cached; `TryFormat` enables allocation-free formatting.

## Data Contract (Invariants)

- `BaseAsset` and `QuoteAsset` are normalized according to `Asset` rules (upper-case ASCII, length `1..11`).
- `Exchange` may be `Exchange.None` (meaning “unknown/not bound to a venue preset”).
- `ToString()` formatting depends on `Exchange` when it matches a known preset; otherwise the generic form is used.
- **Default value**: `default(Symbol)` has empty assets and formats to an empty string (treat as “unset/invalid” unless used as a sentinel).

## Public Properties

| Property | Type | Description | Allowed / Range |
|---|---|---|---|
| `BaseAsset` | `Asset` | Base (left) asset. | Valid `Asset` |
| `QuoteAsset` | `Asset` | Quote (right) asset. | Valid `Asset` |
| `Exchange` | `Exchange` | Composite exchange flags/preset. | Any `Exchange` (typically one preset or `None`) |

## Public Methods

| Method | Description | Arguments (constraints) | Returns / Output |
|---|---|---|---|
| `AddStablecoin(string coin)` | Adds a stable coin ticker to the suffix registry used to split delimiter-less symbols. | `coin`: parseable `Asset` | — |
| `AddStablecoin(Asset coin)` | Same as above. | `coin`: valid `Asset` | — |
| `Create(Asset baseAsset, Asset quoteAsset, Exchange exchange)` | Creates a symbol from components. | `baseAsset`, `quoteAsset`: valid; `exchange`: any | `Symbol` |
| `For(Exchange exchange)` | Returns a new symbol with the same pair, rebound to a different exchange preset. | `exchange`: any | `Symbol` |
| `ToString()` | Returns a cached native string for known presets; otherwise `BASE-QUOTE`. | — | `string` |
| `Parse(string s)` | Parses common symbol forms. Throws on invalid input. | `s`: see “Parsing rules” | `Symbol` |
| `TryParse(ReadOnlySpan<char> text, out Symbol symbol)` | Parses without allocations. | `text`: see “Parsing rules” | `bool`, `symbol` |
| `Get(ReadOnlySpan<char> value)` | Parses and returns a cached instance keyed by its canonical string. Throws on invalid input. | `value`: see “Parsing rules” | `Symbol` |
| `CompareTo(Symbol other)` | Lexicographic compare: base, quote, then preset name. | `other`: any | `int` |
| `Equals(Symbol other)` | Value equality (pair + exchange). | `other`: any | `bool` |
| `Equals(string? s)` | Equality to a string by parsing it. | `s`: must be parseable | `bool` |
| `Equals(object? obj)` | Object equality. | `obj`: must be `Symbol` | `bool` |
| `GetHashCode()` | Hash based on components. | — | `int` |
| `TryFormat(Span<char> destination, out int written)` | Writes native representation to a caller-provided buffer (no allocations). | `destination`: must be large enough | `bool`, `written` |

## Operators

| Operator | Description |
|---|---|
| `==`, `!=` | Value equality. |
| `<`, `>`, `<=`, `>=` | Lexicographic ordering. |
| `Symbol == string`, `Symbol != string` | Compares to a string by parsing it. |

## Parsing Rules (Input Formats)

`Symbol` accepts multiple formats to reduce friction at integration boundaries:

1. **Explicit preset**: `BASE-QUOTE@Preset`
   - Also supports separators `/` and `_` (e.g. `BASE/QUOTE@Preset`).
   - `Preset` may be a known preset name (e.g. `BinanceSpot`) or a known slug (e.g. `binance-futures`).
2. **OKX-like native**:
   - `BASE-QUOTE` → treated as OKX Spot
   - `BASE-QUOTE-SWAP` → treated as OKX Swap (perpetual, USD-margined)
   - `BASE-USD-YYYYMMDD` → treated as OKX Delivery futures (USD-margined)
3. **Delimiter-less**: `BASE{STABLE}`
   - Example: `BTCUSDT` → split by the longest configured stable-coin suffix.
   - By default, successful delimiter-less parsing binds `Exchange` to `Binance | Spot` so the symbol round-trips to `BTCUSDT`.
4. **Generic**: `BASE-QUOTE` / `BASE/QUOTE` / `BASE_QUOTE`
   - If no venue can be inferred, `Exchange` is set to `Exchange.None`.

## Formatting Rules

- If `Exchange` matches a known preset:
  - Binance/Bybit: `BASEQUOTE` (no delimiter)
  - OKX Spot: `BASE-QUOTE`
  - OKX Perpetual/Swap: `BASE-QUOTE-SWAP`
  - KuCoin Spot: `BASE-QUOTE`
- Otherwise: `BASE-QUOTE`

## Error Handling

- `Parse` throws `FormatException` on invalid input.
- Prefer `TryParse` on hot paths or when validating external inputs.

## Thread-Safety Notes

- `ToString()` caching uses a `ConcurrentDictionary<Symbol, string>`.
- The stable-coin registry is a mutable `HashSet<string>`; `AddStablecoin(...)` is intended for **startup-time configuration** (avoid concurrent writes at runtime).

## Examples

### Parse various formats

```csharp
using CryptoCore.Primitives;

var s1 = Symbol.Parse("BTC-USDT");              // generic, Exchange = None
var s2 = Symbol.Parse("BTCUSDT");               // delimiter-less, defaults to Binance|Spot
var s3 = Symbol.Parse("BTC-USDT@okx");          // explicit preset via slug
var s4 = Symbol.Parse("BTC-USDT-SWAP");         // OKX swap inference
```

### Round-trip to native exchange format

```csharp
var sym = Symbol.Create(Asset.BTC, Asset.USDT, Exchange.Binance | Exchange.Spot);
Console.WriteLine(sym.ToString()); // "BTCUSDT"

var okx = sym.For(Exchange.OKX | Exchange.Spot);
Console.WriteLine(okx.ToString()); // "BTC-USDT"
```

### Allocation-free formatting with `TryFormat`

```csharp
Span<char> buf = stackalloc char[32];
if (sym.TryFormat(buf, out var written))
{
    var text = new string(buf[..written]);
    // use 'text'
}
```

### Cache canonical instances with `Get(...)`

```csharp
using CryptoCore.Primitives;

var a = Symbol.Get("btc-usdt@binance"); // parses + canonicalizes to Binance spot
var b = Symbol.Get("BTCUSDT");          // delimiter-less Binance spot

Console.WriteLine(a.Equals(b));  // True
Console.WriteLine(a.ToString()); // "BTCUSDT" (native Binance spot)
```

### Extend stable-coin suffix splitting

```csharp
// Configure at startup:
Symbol.AddStablecoin("FDUSD");

var sym = Symbol.Parse("ETHFDUSD"); // now splits as ETH / FDUSD
```
