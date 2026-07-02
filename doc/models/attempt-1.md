
# Attempt 1

*This model accepts additional fields of type object.*

## Structure

`Attempt1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientIp` | `string` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Successful` | `bool` | Required | - |
| `Country` | `string` | Required | - |
| `ProcessingTime` | `int` | Required | - |
| `Extra` | [`Extra`](../../doc/models/extra.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Attempt1 attempt1 = new Attempt1
{
    ClientIp = "149.86.53.48",
    Type = "execute",
    PaymentMethod = "VISA",
    Flow = "payform",
    Successful = true,
    Country = "US",
    ProcessingTime = 1690295205,
    Extra = new Extra
    {
        ExpiryMonth = "10",
        Amount = 9,
        CardIssuer = "1-800-432-3117",
        MaskedPan = "411111XXXXXX1111",
        CardBrand = "VISA",
        CardIssuerCountry = "US",
        CardholderName = "dk",
        ExpiryYear = "23",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

