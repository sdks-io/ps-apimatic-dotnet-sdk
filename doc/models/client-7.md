
# Client 7

*This model accepts additional fields of type object.*

## Structure

`Client7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `Gender` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client7 client7 = new Client7
{
    Email = "rahul@gmail.com",
    Country = "GB",
    City = "London",
    StateCode = "QLD",
    FullName = "Rahul Jain",
    StreetAddress = "10 New Burlington Street Apt. 214",
    ZipCode = "W1S 3BE",
    Phone = "+44 9876543210",
    Gender = "M",
    DateOfBirth = "1970-07-10",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

