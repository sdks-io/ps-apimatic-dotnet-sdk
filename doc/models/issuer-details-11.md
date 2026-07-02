
# Issuer Details 11

*This model accepts additional fields of type object.*

## Structure

`IssuerDetails11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankAccounts` | [`List<BankAccount>`](../../doc/models/bank-account.md) | Required | - |
| `LegalName` | `string` | Required | - |
| `BrandName` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

IssuerDetails11 issuerDetails11 = new IssuerDetails11
{
    BankAccounts = new List<BankAccount>
    {
        new BankAccount
        {
            BankAccountProp = "",
            BankCode = "",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    LegalName = "newbrand",
    BrandName = "newbrand",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

