
# Transaction Data 7

*This model accepts additional fields of type object.*

## Structure

`TransactionData7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | [`Extra10`](../../doc/models/extra-10.md) | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | [`List<Attempt5>`](../../doc/models/attempt-5.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData7 transactionData7 = new TransactionData7
{
    PaymentMethod = "",
    Flow = "payform",
    Extra = new Extra10
    {
        Amount = 1,
        MaskedPan = "INTERAC-ETRANSFER",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Country = "",
    Attempts = new List<Attempt5>
    {
        new Attempt5
        {
            ClientIp = "103.59.75.42, 172.71.186.102, 130.176.183.14",
            Type = "execute",
            PaymentMethod = "INTERAC-ETRANSFER",
            Flow = "payform",
            Successful = true,
            Country = "INTERAC",
            ProcessingTime = 1737549663,
            Extra = new Extra10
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

