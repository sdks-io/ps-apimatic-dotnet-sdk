
# Transaction Data 37

*This model accepts additional fields of type object.*

## Structure

`TransactionData37`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | [`Extra52`](../../doc/models/extra-52.md) | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | [`List<Attempt26>`](../../doc/models/attempt-26.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData37 transactionData37 = new TransactionData37
{
    PaymentMethod = "",
    Flow = "payform",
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
    Country = "",
    Attempts = new List<Attempt26>
    {
        new Attempt26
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
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

