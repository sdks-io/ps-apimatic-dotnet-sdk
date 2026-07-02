
# Issuer Details

*This model accepts additional fields of type object.*

## Structure

`IssuerDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Website` | `string` | Required | - |
| `LegalStreetAddress` | `string` | Required | - |
| `LegalCountry` | `string` | Required | - |
| `LegalCity` | `string` | Required | - |
| `LegalZipCode` | `string` | Required | - |
| `BankAccounts` | `object` | Required | - |
| `LegalName` | `string` | Required | - |
| `BrandName` | `string` | Required | - |
| `RegistrationNumber` | `string` | Required | - |
| `TaxNumber` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

IssuerDetails issuerDetails = new IssuerDetails
{
    Website = "",
    LegalStreetAddress = "",
    LegalCountry = "",
    LegalCity = "",
    LegalZipCode = "",
    BankAccounts = new List<object>
    {
        ApiHelper.JsonDeserialize<object>("{}"),
    },
    LegalName = "Final_cashier",
    BrandName = "Final_cashier",
    RegistrationNumber = "",
    TaxNumber = "",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

