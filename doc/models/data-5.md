
# Data 5

*This model accepts additional fields of type object.*

## Structure

`Data5`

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

Data5 data5 = new Data5
{
    MerchantId = 4388,
    Username = "testprithvimerchant18",
    Email = "test18@paysecure.co",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

