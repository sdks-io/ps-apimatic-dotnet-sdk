
# Gateway 1 Error

## Class Name

`Gateway1Error`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`Error7`](../../../doc/models/error-7.md) | Gateway1Error.FromError7(Error7 error7) |
| `string` | Gateway1Error.FromString(string mString) |

## Error7

### Initialization Code

#### Example

```csharp
Gateway1Error value = Gateway1Error.FromError7(
    new Error7
    {
        Code = "error",
        Message = "Bank does not provide balance",
    }
);
```

## string

### Initialization Code

#### Example

```csharp
Gateway1Error value = Gateway1Error.FromString("String0");
```

