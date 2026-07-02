
# Transaction Data 2

*This model accepts additional fields of type object.*

## Structure

`TransactionData2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | [`Extra`](../../doc/models/extra.md) | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | [`List<Attempt1>`](../../doc/models/attempt-1.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData2 transactionData2 = new TransactionData2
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
    Attempts = new List<Attempt1>
    {
        new Attempt1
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
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

