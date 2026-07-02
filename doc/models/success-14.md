
# Success 14

*This model accepts additional fields of type object.*

## Structure

`Success14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SessionUrl` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `CustomerId` | `string` | Required | - |
| `SessionId` | `string` | Required | - |
| `ExpiryOn` | `int` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Success14 success14 = new Success14
{
    SessionUrl = "https://api.choicepay.ca/payment-session/6963533a0a18ea65153a81e7/",
    BrandId = "brand_id_value",
    CustomerId = "69034a5a61b460084d20c23b",
    SessionId = "6963533a0a18ea65153a81e7",
    ExpiryOn = 1768117950,
    CreatedOn = 1768117050,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

