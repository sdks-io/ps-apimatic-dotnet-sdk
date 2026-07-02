
# Extra 57

*This model accepts additional fields of type object.*

## Structure

`Extra57`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `double` | Required | - |
| `MaskedPan` | `string` | Required | - |
| `CardBrand` | `string` | Required | - |
| `CardIssuerCountry` | `string` | Required | - |
| `CardholderName` | `string` | Required | - |
| `ExpiryMonth` | `string` | Optional | - |
| `CardIssuer` | `string` | Optional | - |
| `CardType` | `string` | Optional | - |
| `ExpiryYear` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Extra57 extra57 = new Extra57
{
    Amount = 10,
    MaskedPan = "VISA",
    CardBrand = "VISA",
    CardIssuerCountry = "VISA",
    CardholderName = "Test user",
    ExpiryMonth = "expiry_month8",
    CardIssuer = "card_issuer4",
    CardType = "card_type6",
    ExpiryYear = "expiry_year6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

