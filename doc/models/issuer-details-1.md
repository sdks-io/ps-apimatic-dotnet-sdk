
# Issuer Details 1

*This model accepts additional fields of type object.*

## Structure

`IssuerDetails1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Website` | `string` | Required | - |
| `LegalStreetAddress` | `string` | Required | - |
| `LegalCountry` | `string` | Required | - |
| `LegalCity` | `string` | Required | - |
| `LegalZipCode` | `string` | Required | - |
| `BankAccounts` | [`List<BankAccount>`](../../doc/models/bank-account.md) | Required | - |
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

IssuerDetails1 issuerDetails1 = new IssuerDetails1
{
    Website = "",
    LegalStreetAddress = "",
    LegalCountry = "",
    LegalCity = "",
    LegalZipCode = "",
    BankAccounts = new List<BankAccount>
    {
        new BankAccount
        {
            BankAccountProp = "",
            BankCode = "",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    LegalName = "shoes",
    BrandName = "shoes",
    RegistrationNumber = "",
    TaxNumber = "",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

