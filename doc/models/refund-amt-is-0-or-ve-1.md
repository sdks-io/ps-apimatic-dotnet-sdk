
# Refund Amt Is 0 or Ve 1

*This model accepts additional fields of type object.*

## Structure

`RefundAmtIs0OrVe1`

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

RefundAmtIs0OrVe1 refundAmtIs0OrVe1 = new RefundAmtIs0OrVe1
{
    Message = "Refund amount must be greater than 0",
    Code = "validation_error",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

