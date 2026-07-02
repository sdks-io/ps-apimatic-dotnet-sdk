
# Refund on an Already Refunded Purchase 1

*This model accepts additional fields of type object.*

## Structure

`RefundOnAnAlreadyRefundedPurchase1`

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

RefundOnAnAlreadyRefundedPurchase1 refundOnAnAlreadyRefundedPurchase1 = new RefundOnAnAlreadyRefundedPurchase1
{
    Message = "Purchase has already been fully refunded",
    Code = "transaction_error",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

