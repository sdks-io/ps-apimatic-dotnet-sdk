
# Beneficiary Detail 3

*This model accepts additional fields of type object.*

## Structure

`BeneficiaryDetail3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankAccountName` | `string` | Required | - |
| `BankAccountNumber` | `string` | Required | - |
| `BankName` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

BeneficiaryDetail3 beneficiaryDetail3 = new BeneficiaryDetail3
{
    BankAccountName = "Rahul Agarwal",
    BankAccountNumber = "645101511808",
    BankName = "ICICI Bank",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

