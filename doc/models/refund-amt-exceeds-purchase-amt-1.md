
# Refund Amt Exceeds Purchase Amt 1

*This model accepts additional fields of type object.*

## Structure

`RefundAmtExceedsPurchaseAmt1`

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

RefundAmtExceedsPurchaseAmt1 refundAmtExceedsPurchaseAmt1 = new RefundAmtExceedsPurchaseAmt1
{
    Message = "Refund amount exceeds refundable amount",
    Code = "validation_error",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

