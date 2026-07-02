
# Partial Refund Api Request

*This model accepts additional fields of type object.*

## Structure

`PartialRefundApiRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `string` | Required | - |
| `Reason` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PartialRefundApiRequest partialRefundApiRequest = new PartialRefundApiRequest
{
    Amount = "5.12",
    Reason = "Partial Refunds Testing",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

