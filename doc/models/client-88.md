
# Client 88

*This model accepts additional fields of type object.*

## Structure

`Client88`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `Gender` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client88 client88 = new Client88
{
    CustomerId = "NA",
    Email = "alpha7.bravo@bravapay.com",
    DateOfBirth = "2004-04-31",
    StreetAddress = "10 New Burlington StreetApt. 214",
    Country = "GB",
    City = "London",
    ZipCode = "SW1A0AA",
    FullName = "shiba sharma",
    Phone = "+447755564318",
    Gender = "male",
    StateCode = "LND",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

