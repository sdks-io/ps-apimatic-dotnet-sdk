
# Attempt 27

*This model accepts additional fields of type object.*

## Structure

`Attempt27`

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
| `Extra` | [`Extra52`](../../doc/models/extra-52.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Attempt27 attempt27 = new Attempt27
{
    ClientIp = "183.82.186.156",
    Type = "execute",
    PaymentMethod = "VISA",
    Flow = "payform",
    Successful = true,
    Country = "CH",
    ProcessingTime = 1777914887,
    Extra = new Extra52
    {
        ExpiryMonth = "04",
        Amount = 1,
        CardIssuer = "REVOLUT BANK UAB",
        MaskedPan = "41659827****0724",
        CardBrand = "VISA",
        CardIssuerCountry = "CH",
        CardType = "DEBIT",
        CardholderName = "Amit Hooja",
        ExpiryYear = "31",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

