
# Refund Amt Is 0 or Ve Exception

*This model accepts additional fields of type object.*

## Structure

`RefundAmtIs0OrVeException`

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
    if (e is RefundAmtIs0OrVeException)
    {
        // TODO: Handle RefundAmtIs0OrVeException
        Console.WriteLine(e.Message);
    }
}
```

