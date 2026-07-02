
# Attempt 2

*This model accepts additional fields of type object.*

## Structure

`Attempt2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientIp` | `string` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Optional | - |
| `Flow` | `string` | Optional | - |
| `Successful` | `bool` | Required | - |
| `Country` | `string` | Optional | - |
| `ProcessingTime` | `int` | Required | - |
| `Extra` | [`Extra5`](../../doc/models/extra-5.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Attempt2 attempt2 = new Attempt2
{
    ClientIp = "149.86.53.48",
    Type = "execute",
    Successful = true,
    ProcessingTime = 1690295205,
    Extra = new Extra5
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
    },
    PaymentMethod = "VISA",
    Flow = "payform",
    Country = "US",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

