
# Beneficiary Detail 6

*This model accepts additional fields of type object.*

## Structure

`BeneficiaryDetail6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Upi` | `string` | Required | - |
| `TransferType` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

BeneficiaryDetail6 beneficiaryDetail6 = new BeneficiaryDetail6
{
    Upi = "charles.babbage@okhdfc",
    TransferType = "UPI",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

