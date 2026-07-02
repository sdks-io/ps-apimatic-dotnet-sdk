
# Client 2

*This model accepts additional fields of type object.*

## Structure

`Client2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankAccount` | `string` | Required | - |
| `BankCode` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `PersonalCode` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `ShippingStreetAddress` | `string` | Required | - |
| `ShippingCountry` | `string` | Required | - |
| `ShippingCity` | `string` | Required | - |
| `ShippingZipCode` | `string` | Required | - |
| `Cc` | `List<string>` | Required | - |
| `Bcc` | `List<string>` | Required | - |
| `LegalName` | `string` | Required | - |
| `BrandName` | `string` | Required | - |
| `RegistrationNumber` | `string` | Required | - |
| `TaxNumber` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Client2 client2 = new Client2
{
    BankAccount = "",
    BankCode = "",
    Email = "example@paysecure.net",
    Phone = "",
    FullName = "",
    DateOfBirth = "",
    PersonalCode = "",
    StreetAddress = "test test",
    Country = "IN",
    City = "123",
    ZipCode = "234567",
    ShippingStreetAddress = "",
    ShippingCountry = "",
    ShippingCity = "",
    ShippingZipCode = "",
    Cc = new List<string>
    {

    },
    Bcc = new List<string>
    {

    },
    LegalName = "",
    BrandName = "",
    RegistrationNumber = "",
    TaxNumber = "",
    StateCode = "ca",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

