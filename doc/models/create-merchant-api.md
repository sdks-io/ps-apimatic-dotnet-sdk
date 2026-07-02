
# Create Merchant Api

*This model accepts additional fields of type object.*

## Structure

`CreateMerchantApi`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data5`](../../doc/models/data-5.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreateMerchantApi createMerchantApi = new CreateMerchantApi
{
    Status = "success",
    Data = new Data5
    {
        MerchantId = 4389,
        Username = "testprithvimerchant18",
        Email = "test18@paysecure.co",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Merchant created successfully",
    ReqId = "abcd",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

