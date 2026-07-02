
# Success 51 Exception

*This model accepts additional fields of type object.*

## Structure

`Success51Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RefundId` | `string` | Required | - |
| `PurchaseId` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `RefundOn` | `int` | Required | - |
| `Status` | `string` | Required | - |
| `Reason` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is Success51Exception)
    {
        // TODO: Handle Success51Exception
        Console.WriteLine(e.Message);
    }
}
```

