
# Extra 52

*This model accepts additional fields of type object.*

## Structure

`Extra52`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExpiryMonth` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `CardIssuer` | `string` | Required | - |
| `MaskedPan` | `string` | Required | - |
| `CardBrand` | `string` | Required | - |
| `CardIssuerCountry` | `string` | Required | - |
| `CardType` | `string` | Required | - |
| `CardholderName` | `string` | Required | - |
| `ExpiryYear` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Extra52 extra52 = new Extra52
{
    ExpiryMonth = "07",
    Amount = 22,
    CardIssuer = "CIAGROUP",
    MaskedPan = "55555555****4444",
    CardBrand = "MASTER",
    CardIssuerCountry = "BR",
    CardType = "DEBIT",
    CardholderName = "rahul",
    ExpiryYear = "30",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

