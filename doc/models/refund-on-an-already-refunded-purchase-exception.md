
# Refund on an Already Refunded Purchase Exception

*This model accepts additional fields of type object.*

## Structure

`RefundOnAnAlreadyRefundedPurchaseException`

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
    if (e is RefundOnAnAlreadyRefundedPurchaseException)
    {
        // TODO: Handle RefundOnAnAlreadyRefundedPurchaseException
        Console.WriteLine(e.Message);
    }
}
```

