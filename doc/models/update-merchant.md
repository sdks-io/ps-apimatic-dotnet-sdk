
# Update Merchant

*This model accepts additional fields of type object.*

## Structure

`UpdateMerchant`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data7`](../../doc/models/data-7.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

UpdateMerchant updateMerchant = new UpdateMerchant
{
    Status = "success",
    Data = new Data7
    {
        MerchantId = 4389,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Merchant details updated successfully",
    ReqId = "123",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

