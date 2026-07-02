
# Delete Merchant Token

*This model accepts additional fields of type object.*

## Structure

`DeleteMerchantToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data13`](../../doc/models/data-13.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

DeleteMerchantToken deleteMerchantToken = new DeleteMerchantToken
{
    Status = "success",
    Data = new Data13
    {
        MerchantId = 4389,
        Username = "testprithvimerchant18",
        Email = "email6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Merchant token deleted successfully",
    ReqId = "123",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

