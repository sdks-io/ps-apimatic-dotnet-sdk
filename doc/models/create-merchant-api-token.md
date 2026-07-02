
# Create Merchant Api Token

*This model accepts additional fields of type object.*

## Structure

`CreateMerchantApiToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data8`](../../doc/models/data-8.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreateMerchantApiToken createMerchantApiToken = new CreateMerchantApiToken
{
    Status = "success",
    Data = new Data8
    {
        MerchantId = 4389,
        ApiKey = "baf09d9df4bfae6af3db9901bb22ab235b8eb8104f6c45f97570104c31b1cd4c",
        IsSandbox = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Merchant token generated successfully",
    ReqId = "abcd",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

