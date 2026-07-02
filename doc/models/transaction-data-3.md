
# Transaction Data 3

*This model accepts additional fields of type object.*

## Structure

`TransactionData3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | [`Extra`](../../doc/models/extra.md) | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | [`List<Attempt2>`](../../doc/models/attempt-2.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData3 transactionData3 = new TransactionData3
{
    PaymentMethod = "",
    Flow = "payform",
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
    Country = "",
    Attempts = new List<Attempt2>
    {
        new Attempt2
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
        },
        new Attempt2
        {
            ClientIp = "149.86.53.48",
            Type = "refund",
            Successful = true,
            ProcessingTime = 1690302819,
            Extra = new Extra5
            {
                Amount = 9,
                ExpiryMonth = "expiry_month6",
                CardIssuer = "card_issuer2",
                MaskedPan = "masked_pan8",
                CardBrand = "card_brand0",
                CardIssuerCountry = "card_issuer_country4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            PaymentMethod = "payment_method6",
            Flow = "flow8",
            Country = "country0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

