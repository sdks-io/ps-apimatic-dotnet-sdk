
# Client 65

*This model accepts additional fields of type object.*

## Structure

`Client65`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client65 client65 = new Client65
{
    Email = "example22@paysecure.net",
    Country = "IN",
    City = "123",
    StateCode = "ca",
    StreetAddress = "test test",
    ZipCode = "234567",
    Phone = "9999999999",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

