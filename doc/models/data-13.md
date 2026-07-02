
# Data 13

*This model accepts additional fields of type object.*

## Structure

`Data13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantId` | `int` | Required | - |
| `Username` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Data13 data13 = new Data13
{
    MerchantId = 4389,
    Username = "testprithvimerchant18",
    Email = "email6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

