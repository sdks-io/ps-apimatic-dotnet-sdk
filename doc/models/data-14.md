
# Data 14

*This model accepts additional fields of type object.*

## Structure

`Data14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int` | Required | - |
| `Name` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `MerchantId` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Data14 data14 = new Data14
{
    Id = 1000077,
    Name = "Sample brand name2",
    BrandId = "1d01b37c-bd35-4727-85f9-f0b1448dad67",
    MerchantId = 4230,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

