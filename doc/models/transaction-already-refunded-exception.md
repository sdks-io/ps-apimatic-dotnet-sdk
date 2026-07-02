
# Transaction Already Refunded Exception

*This model accepts additional fields of type object.*

## Structure

`TransactionAlreadyRefundedException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageProperty` | `string` | Required | - |
| `Code` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is TransactionAlreadyRefundedException)
    {
        // TODO: Handle TransactionAlreadyRefundedException
        Console.WriteLine(e.Message);
    }
}
```

