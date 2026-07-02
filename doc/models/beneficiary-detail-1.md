
# Beneficiary Detail 1

*This model accepts additional fields of type object.*

## Structure

`BeneficiaryDetail1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankAccountName` | `string` | Required | - |
| `BankAccountNumber` | `string` | Required | - |
| `IfscCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

BeneficiaryDetail1 beneficiaryDetail1 = new BeneficiaryDetail1
{
    BankAccountName = "Rahul Jain",
    BankAccountNumber = "123456789012",
    IfscCode = "HDFC021212",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

