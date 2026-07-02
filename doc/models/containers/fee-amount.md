
# Fee Amount

## Class Name

`FeeAmount`

## Cases

| Type | Factory Method |
|  --- | --- |
| `double` | FeeAmount.FromPrecision(double precision) |
| `int` | FeeAmount.FromNumber(int number) |

## double

### Initialization Code

#### Example

```csharp
FeeAmount value = FeeAmount.FromPrecision(0);
```

## int

### Initialization Code

#### Example

```csharp
FeeAmount value = FeeAmount.FromNumber(0);
```

