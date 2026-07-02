
# Extra 5

*This model accepts additional fields of type object.*

## Structure

`Extra5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExpiryMonth` | `string` | Optional | - |
| `Amount` | `int` | Required | - |
| `CardIssuer` | `string` | Optional | - |
| `MaskedPan` | `string` | Optional | - |
| `CardBrand` | `string` | Optional | - |
| `CardIssuerCountry` | `string` | Optional | - |
| `CardholderName` | `string` | Optional | - |
| `ExpiryYear` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Extra5 extra5 = new Extra5
{
    Amount = 9,
    ExpiryMonth = "10",
    CardIssuer = "1-800-432-3117",
    MaskedPan = "411111XXXXXX1111",
    CardBrand = "VISA",
    CardIssuerCountry = "US",
    CardholderName = "dk",
    ExpiryYear = "23",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

