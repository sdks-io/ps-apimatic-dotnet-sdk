
# Attempt 28

*This model accepts additional fields of type object.*

## Structure

`Attempt28`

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
| `Extra` | [`Extra57`](../../doc/models/extra-57.md) | Required | - |
| `Error` | [`Error`](../../doc/models/error.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Attempt28 attempt28 = new Attempt28
{
    ClientIp = "49.36.232.107",
    Type = "execute",
    PaymentMethod = "VISA",
    Flow = "payform",
    Successful = false,
    Country = "VISA",
    ProcessingTime = 1769188612,
    Extra = new Extra57
    {
        Amount = 10,
        MaskedPan = "VISA",
        CardBrand = "VISA",
        CardIssuerCountry = "VISA",
        CardholderName = "Test user",
        ExpiryMonth = "expiry_month6",
        CardIssuer = "card_issuer2",
        CardType = "card_type8",
        ExpiryYear = "expiry_year4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Error = new Error
    {
        Message = "This customer can not be processed !",
        Code = "transaction_error",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

