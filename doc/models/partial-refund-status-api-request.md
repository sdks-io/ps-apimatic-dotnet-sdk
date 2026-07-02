
# Partial Refund Status Api Request

*This model accepts additional fields of type object.*

## Structure

`PartialRefundStatusApiRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RefundId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PartialRefundStatusApiRequest partialRefundStatusApiRequest = new PartialRefundStatusApiRequest
{
    RefundId = "refundid",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

