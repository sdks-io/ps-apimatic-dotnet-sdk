
# Client 80

*This model accepts additional fields of type object.*

## Structure

`Client80`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client80 client80 = new Client80
{
    CustomerId = "685fa7d7b93cc30dd78956c1",
    Email = "rahul+7@paysecure.net",
    Phone = "+918839471520",
    FullName = "Rahul Agarwal",
    StreetAddress = "Vaishali Jaipur",
    Country = "FR",
    City = "jaipur",
    ZipCode = "202020",
    StateCode = "RA",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

