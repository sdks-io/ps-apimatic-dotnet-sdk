
# Extra

*This model accepts additional fields of type object.*

## Structure

`Extra`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExpiryMonth` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `CardIssuer` | `string` | Required | - |
| `MaskedPan` | `string` | Required | - |
| `CardBrand` | `string` | Required | - |
| `CardIssuerCountry` | `string` | Required | - |
| `CardholderName` | `string` | Required | - |
| `ExpiryYear` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Extra extra = new Extra
{
    ExpiryMonth = "10",
    Amount = 100,
    CardIssuer = "1-800-432-3117",
    MaskedPan = "411111XXXXXX1111",
    CardBrand = "VISA",
    CardIssuerCountry = "US",
    CardholderName = "dk",
    ExpiryYear = "23",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

