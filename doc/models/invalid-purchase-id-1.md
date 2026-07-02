
# Invalid Purchase Id 1

*This model accepts additional fields of type object.*

## Structure

`InvalidPurchaseId1`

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

InvalidPurchaseId1 invalidPurchaseId1 = new InvalidPurchaseId1
{
    Message = "Transaction not found",
    Code = "transaction_error",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

