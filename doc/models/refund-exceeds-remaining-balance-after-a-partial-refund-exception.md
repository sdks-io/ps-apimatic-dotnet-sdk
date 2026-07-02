
# Refund Exceeds Remaining Balance after a Partial Refund Exception

*This model accepts additional fields of type object.*

## Structure

`RefundExceedsRemainingBalanceAfterAPartialRefundException`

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
    if (e is RefundExceedsRemainingBalanceAfterAPartialRefundException)
    {
        // TODO: Handle RefundExceedsRemainingBalanceAfterAPartialRefundException
        Console.WriteLine(e.Message);
    }
}
```

