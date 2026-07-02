
# Create Brand Id

*This model accepts additional fields of type object.*

## Structure

`CreateBrandId`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data14`](../../doc/models/data-14.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreateBrandId createBrandId = new CreateBrandId
{
    Status = "success",
    Data = new Data14
    {
        Id = 1000077,
        Name = "Sample brand name2",
        BrandId = "1d01b37c-bd35-4727-85f9-f0b1448dad67",
        MerchantId = 4230,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Brand created successfully",
    ReqId = "123",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

