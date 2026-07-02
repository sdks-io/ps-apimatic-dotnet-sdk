
# Beneficiary Detail

*This model accepts additional fields of type object.*

## Structure

`BeneficiaryDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankAccountNumber` | `string` | Required | - |
| `Upi` | `string` | Required | - |
| `TransferType` | `string` | Required | - |
| `IfscCode` | `string` | Required | - |
| `PayeeName` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

BeneficiaryDetail beneficiaryDetail = new BeneficiaryDetail
{
    BankAccountNumber = "123456789011",
    Upi = "charles.babbage@okhdfc",
    TransferType = "IMPS",
    IfscCode = "SBIN0001077",
    PayeeName = "deepak singhal",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

