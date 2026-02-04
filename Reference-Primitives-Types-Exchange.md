# Exchange (`CryptoCore.Primitives.Exchange`)

`Exchange` is a 64-bit **bit flags** enum that encodes:

- market type (Spot/Futures/Options/Swap/Margin),
- contract attributes (Perpetual/Delivery, margin type),
- venue (Binance/OKX/KuCoin/Bybit/…),

in a single value to enable fast filtering, routing, and formatting.

## Purpose

Use `Exchange` to:

- represent both **where** a symbol trades (venue) and **what** it is (market/contract),
- filter streams by bit masks,
- serialize/deserialize presets (e.g. `binance-futures`, `okx-swap`) via `Description` slugs.

## Data Contract (Invariants)

- Underlying type: `ulong`
- Bit layout:
  - Bits `0..7`   : market type flags
  - Bits `8..15`  : contract attribute flags
  - Bits `16..47` : venue flags
  - Bits `48..63` : reserved

## Public Properties

This is an enum; it exposes **no public properties**.

| Property | Type | Description | Allowed / Range |
|---|---|---|---|
| — | — | — | — |

## Public Methods

This is an enum; it exposes **no public methods**.

| Method | Description | Arguments (constraints) | Returns / Output |
|---|---|---|---|
| — | — | — | — |

## Values and Masks

### Masks

| Name | Hex value | Meaning |
|---|---:|---|
| `MarketMask` | `0x...00FF` | Market type bits (`0..7`). |
| `ContractMask` | `0x...FF00` | Contract attribute bits (`8..15`). |
| `VenueMask` | `0x...FFFF0000` | Venue bits (`16..47`). |
| `ReservedMask` | `0xFFFF0000_0000_0000` | Reserved bits (`48..63`). |

### Core flags (examples)

| Category | Example values | Notes |
|---|---|---|
| Market type | `Spot`, `Futures`, `Options`, `Swap`, `Margin` | Can be combined if the system needs capability flags. |
| Contract | `Perpetual`, `Delivery`, `CoinMargined`, `UsdMargined` | Typically used with futures/swaps. |
| Venue | `Binance`, `OKX`, `KuCoin`, `Bybit`, `Deribit`, `Bitget` | One venue bit per exchange. |

### Presets

Some composite values have a `Description` slug (e.g. `binance-futures`) and are intended to be used as canonical presets:

- `BinanceSpot`
- `BinanceFutures`
- `OKXSpot`
- `OKXFutures`
- `OKXSwap`
- `KuCoinSpot`
- `KuCoinFutures`

## Recommended Usage Patterns

- Prefer **bitwise checks** on hot paths:
  - `(x & Exchange.Binance) != 0` instead of `x.HasFlag(Exchange.Binance)`.
- Use masks to extract groups:
  - `var venue = x & Exchange.VenueMask;`
  - `var market = x & Exchange.MarketMask;`
  - `var contract = x & Exchange.ContractMask;`

For higher-level convenience predicates and slug parsing, see `CryptoCore.Extensions.ExchangeExtensions` (used by `Symbol` parsing and formatting).

## Examples

### Construct a composite value

```csharp
using CryptoCore.Primitives;

var x = Exchange.Binance | Exchange.Futures | Exchange.Perpetual | Exchange.UsdMargined;
```

### Filter by venue

```csharp
if ((x & Exchange.Binance) != 0)
{
    // route to Binance connector
}
```

### Extract groups

```csharp
var venue = x & Exchange.VenueMask;
var market = x & Exchange.MarketMask;
var contract = x & Exchange.ContractMask;
```
