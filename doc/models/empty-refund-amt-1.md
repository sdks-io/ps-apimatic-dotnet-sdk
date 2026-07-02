
# Empty Refund Amt 1

*This model accepts additional fields of type object.*

## Structure

`EmptyRefundAmt1`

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

EmptyRefundAmt1 emptyRefundAmt1 = new EmptyRefundAmt1
{
    Message = "Amount is required",
    Code = "validation_error",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

