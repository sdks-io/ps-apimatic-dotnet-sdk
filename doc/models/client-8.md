
# Client 8

*This model accepts additional fields of type object.*

## Structure

`Client8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `City` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client8 client8 = new Client8
{
    Email = "seo2009@test.com",
    StreetAddress = "10 New Burlington Street Apt. 214",
    City = "London",
    FullName = "Test test",
    ZipCode = "W1S 3BE",
    Country = "CA",
    StateCode = "QLD",
    Phone = "+447755564318",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

