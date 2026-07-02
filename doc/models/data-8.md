
# Data 8

*This model accepts additional fields of type object.*

## Structure

`Data8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantId` | `int` | Required | - |
| `ApiKey` | `string` | Required | - |
| `IsSandbox` | `bool` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Data8 data8 = new Data8
{
    MerchantId = 4389,
    ApiKey = "baf09d9df4bfae6af3db9901bb22ab235b8eb8104f6c45f97570104c31b1cd4c",
    IsSandbox = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

