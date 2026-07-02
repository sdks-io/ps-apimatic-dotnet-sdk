
# Transaction Data 6

*This model accepts additional fields of type object.*

## Structure

`TransactionData6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | [`Extra8`](../../doc/models/extra-8.md) | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | [`List<Attempt4>`](../../doc/models/attempt-4.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData6 transactionData6 = new TransactionData6
{
    PaymentMethod = "",
    Flow = "payform",
    Extra = new Extra8
    {
        Amount = 1,
        MaskedPan = "INTERAC-ETRANSFER",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Country = "",
    Attempts = new List<Attempt4>
    {
        new Attempt4
        {
            ClientIp = "103.59.75.41, 162.158.88.44, 130.176.93.146",
            Type = "execute",
            PaymentMethod = "INTERAC-ETRANSFER",
            Flow = "payform",
            Successful = true,
            Country = "INTERAC-ETRANSFER",
            ProcessingTime = 1743769855,
            Extra = new Extra8
            {
                Amount = 1,
                MaskedPan = "INTERAC-ETRANSFER",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

