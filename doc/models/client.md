
# Client

*This model accepts additional fields of type object.*

## Structure

`Client`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `City` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client client = new Client
{
    Email = "rahultest@gmail.com",
    StreetAddress = "Praça João da Silva Machado, 909",
    City = "Jaipur",
    FullName = "Rahul Agarwal",
    ZipCode = "01000-000",
    Country = "IN",
    DateOfBirth = "1991-07-10",
    StateCode = "SP",
    Phone = "+91 9634458881",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

