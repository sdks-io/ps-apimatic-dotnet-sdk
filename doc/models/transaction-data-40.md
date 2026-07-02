
# Transaction Data 40

*This model accepts additional fields of type object.*

## Structure

`TransactionData40`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | [`Extra52`](../../doc/models/extra-52.md) | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | [`List<Attempt27>`](../../doc/models/attempt-27.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData40 transactionData40 = new TransactionData40
{
    PaymentMethod = "",
    Flow = "payform",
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
    Country = "",
    Attempts = new List<Attempt27>
    {
        new Attempt27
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
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

