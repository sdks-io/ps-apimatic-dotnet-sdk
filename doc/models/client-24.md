
# Client 24

*This model accepts additional fields of type object.*

## Structure

`Client24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `TaxNumber` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client24 client24 = new Client24
{
    Email = "test@gmail.com",
    FullName = "test test",
    Country = "BR",
    City = "Brasília",
    StateCode = "SP",
    StreetAddress = "Praça da Bíblia 1308",
    ZipCode = "57312-140",
    DateOfBirth = "1994-31-04",
    Phone = "+558262362732",
    TaxNumber = "39933551809",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

