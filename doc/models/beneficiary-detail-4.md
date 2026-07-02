
# Beneficiary Detail 4

*This model accepts additional fields of type object.*

## Structure

`BeneficiaryDetail4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankName` | `string` | Required | - |
| `BankAccountName` | `string` | Required | - |
| `BankAccountCurrency` | `string` | Required | - |
| `BankAccountNumber` | `string` | Required | - |
| `BankCountryCode` | `string` | Required | - |
| `SwiftCode` | `string` | Required | - |
| `RoutingParam` | [`RoutingParam`](../../doc/models/routing-param.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

BeneficiaryDetail4 beneficiaryDetail4 = new BeneficiaryDetail4
{
    BankName = "DBS Bank",
    BankAccountName = "test test",
    BankAccountCurrency = "SGD",
    BankAccountNumber = "12345640",
    BankCountryCode = "SG",
    SwiftCode = "DBSSSGSG",
    RoutingParam = new RoutingParam
    {
        BankCode = "897678",
        BankBranchCode = "888",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

