
# Refund Amt Exceeds Purchase Amt Exception

*This model accepts additional fields of type object.*

## Structure

`RefundAmtExceedsPurchaseAmtException`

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
    if (e is RefundAmtExceedsPurchaseAmtException)
    {
        // TODO: Handle RefundAmtExceedsPurchaseAmtException
        Console.WriteLine(e.Message);
    }
}
```

