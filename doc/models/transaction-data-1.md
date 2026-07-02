
# Transaction Data 1

*This model accepts additional fields of type object.*

## Structure

`TransactionData1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | [`Extra`](../../doc/models/extra.md) | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | [`List<Attempt>`](../../doc/models/attempt.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData1 transactionData1 = new TransactionData1
{
    PaymentMethod = "",
    Flow = "payform",
    Extra = new Extra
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
    },
    Country = "",
    Attempts = new List<Attempt>
    {
        new Attempt
        {
            ClientIp = "149.86.53.48",
            Type = "execute",
            PaymentMethod = "VISA",
            Flow = "payform",
            Successful = false,
            Country = "US",
            ProcessingTime = 1690294279,
            Extra = new Extra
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
            },
            Error = new Error
            {
                Message = "Transaction Failed",
                Code = "transaction_error",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

