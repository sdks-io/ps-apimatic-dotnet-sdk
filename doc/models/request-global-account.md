
# Request Global Account

*This model accepts additional fields of type object.*

## Structure

`RequestGlobalAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data16`](../../doc/models/data-16.md) | Required | - |
| `Message` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

RequestGlobalAccount requestGlobalAccount = new RequestGlobalAccount
{
    Status = "success",
    Data = new Data16
    {
        Country = "AE",
        Currency = "GBP",
        Status = "pending",
        AccountNo = "GC-AE-GBP-20260506-980-CED9D5",
        CreatedOn = 1778074623,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Global account request submitted",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

