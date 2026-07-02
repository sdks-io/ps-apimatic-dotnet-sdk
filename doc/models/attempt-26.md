
# Attempt 26

*This model accepts additional fields of type object.*

## Structure

`Attempt26`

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
| `Error` | [`Error`](../../doc/models/error.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Attempt26 attempt26 = new Attempt26
{
    ClientIp = "183.83.53.214",
    Type = "execute",
    PaymentMethod = "MASTER",
    Flow = "payform",
    Successful = false,
    Country = "BR",
    ProcessingTime = 1766909179,
    Extra = new Extra52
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
    },
    Error = new Error
    {
        Message = "This customer can not be processed !",
        Code = "no_mid_found",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

