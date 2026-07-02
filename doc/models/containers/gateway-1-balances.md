
# Gateway 1 Balances

## Class Name

`Gateway1Balances`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`Balance1`](../../../doc/models/balance-1.md) | Gateway1Balances.FromBalance1(Balance1 balance1) |
| [`Balance`](../../../doc/models/balance.md) | Gateway1Balances.FromBalance(Balance balance) |

## Balance1

### Initialization Code

#### Example

```csharp
Gateway1Balances value = Gateway1Balances.FromBalance1(
    new Balance1
    {
    }
);
```

## Balance

### Initialization Code

#### Example

```csharp
Gateway1Balances value = Gateway1Balances.FromBalance(
    new Balance
    {
        Currency = "IDR",
        Balance = 250000,
    }
);
```

