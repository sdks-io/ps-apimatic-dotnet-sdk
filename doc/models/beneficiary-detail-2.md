
# Beneficiary Detail 2

*This model accepts additional fields of type object.*

## Structure

`BeneficiaryDetail2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankAccountName` | `string` | Required | - |
| `BankAccountNumber` | `string` | Required | - |
| `BankCountryCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

BeneficiaryDetail2 beneficiaryDetail2 = new BeneficiaryDetail2
{
    BankAccountName = "Rahul Agarwal",
    BankAccountNumber = "645101511808",
    BankCountryCode = "AT",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

