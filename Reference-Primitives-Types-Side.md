# Side (`CryptoCore.Primitives.Side`)

Trade direction with **signed numeric values** to support simple arithmetic.

## Purpose

Use `Side` when you need a direction that can naturally participate in calculations such as:

- `position += (sbyte)side * qty`
- `signedNotional = (sbyte)side * notional`

## Data Contract (Invariants)

- Underlying type: `sbyte`
- Allowed values:
  - `None = 0`
  - `Buy = +1`
  - `Sell = -1`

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

## Values

| Name | Numeric value | Meaning |
|---|---:|---|
| `None` | `0` | Unknown / unset direction. |
| `Buy` | `+1` | Buy direction (positive). |
| `Sell` | `-1` | Sell direction (negative). |

## Examples

### Position arithmetic

```csharp
using CryptoCore.Primitives;

decimal position = 0m;
decimal qty = 0.5m;

position += (sbyte)Side.Buy * qty;  // +0.5
position += (sbyte)Side.Sell * qty; // -0.5
```

### Safe handling of `None`

```csharp
decimal signedQty = side switch
{
    Side.Buy => +qty,
    Side.Sell => -qty,
    _ => 0m
};
```
