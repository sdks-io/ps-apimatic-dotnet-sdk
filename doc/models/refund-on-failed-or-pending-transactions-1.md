
# Refund on Failed or Pending Transactions 1

*This model accepts additional fields of type object.*

## Structure

`RefundOnFailedOrPendingTransactions1`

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

RefundOnFailedOrPendingTransactions1 refundOnFailedOrPendingTransactions1 = new RefundOnFailedOrPendingTransactions1
{
    Message = "Only Purchases with `status == (paid)` can be refunded.",
    Code = "transaction_error",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

