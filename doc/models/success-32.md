
# Success 32

*This model accepts additional fields of type object.*

## Structure

`Success32`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SessionUrl` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `CustomerId` | `string` | Required | - |
| `SessionId` | `string` | Required | - |
| `ExpiryOn` | `int` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `ExpiryInMins` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Success32 success32 = new Success32
{
    SessionUrl = "https://api.paysecure.net/api/v1/session/685bdefb9a1a8f16b3c4489c/",
    BrandId = "<UUID>",
    CustomerId = "685bdd529a1a8f16b3c445a4",
    SessionId = "685cc8515e3af922dd0e8c31",
    ExpiryOn = 1750852223,
    CreatedOn = 1750851323,
    ExpiryInMins = "86400",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

