
# Refund Exceeds Remaining Balance after a Partial Refund 1

*This model accepts additional fields of type object.*

## Structure

`RefundExceedsRemainingBalanceAfterAPartialRefund1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Message` | `string` | Required | - |
| `Code` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

RefundExceedsRemainingBalanceAfterAPartialRefund1 refundExceedsRemainingBalanceAfterAPartialRefund1 = new RefundExceedsRemainingBalanceAfterAPartialRefund1
{
    Message = "Refund amount exceeds refundable amount: 2.0",
    Code = "validation_error",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

