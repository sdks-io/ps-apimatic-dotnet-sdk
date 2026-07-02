
# Transaction Data 41

*This model accepts additional fields of type object.*

## Structure

`TransactionData41`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | [`Extra52`](../../doc/models/extra-52.md) | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | [`List<Attempt28>`](../../doc/models/attempt-28.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData41 transactionData41 = new TransactionData41
{
    PaymentMethod = "",
    Flow = "payform",
    Extra = new Extra52
    {
        ExpiryMonth = "01",
        Amount = 10,
        CardIssuer = "VISION BANK",
        MaskedPan = "42222222*2222",
        CardBrand = "VISA",
        CardIssuerCountry = "SA",
        CardType = "DEBIT",
        CardholderName = "fgjhknms",
        ExpiryYear = "29",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Country = "",
    Attempts = new List<Attempt28>
    {
        new Attempt28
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
        },
        new Attempt28
        {
            ClientIp = "",
            Type = "execute",
            PaymentMethod = "VISA",
            Flow = "payform",
            Successful = false,
            Country = "SA",
            ProcessingTime = 1769188613,
            Extra = new Extra57
            {
                Amount = 10,
                MaskedPan = "42222222*2222",
                CardBrand = "VISA",
                CardIssuerCountry = "SA",
                CardholderName = "fgjhknms",
                ExpiryMonth = "01",
                CardIssuer = "VISION BANK",
                CardType = "DEBIT",
                ExpiryYear = "29",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Error = new Error
            {
                Message = "ERROR_PARSING_GROUP_ID",
                Code = "transaction_error",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

