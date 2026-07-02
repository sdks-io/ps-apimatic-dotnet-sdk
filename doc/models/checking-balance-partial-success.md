
# Checking Balance Partial Success

*This model accepts additional fields of type object.*

## Structure

`CheckingBalancePartialSuccess`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Gateways` | [`List<Gateway1>`](../../doc/models/gateway-1.md) | Required | - |
| `AggregatedBalances` | [`List<AggregatedBalance>`](../../doc/models/aggregated-balance.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Models.Containers;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

CheckingBalancePartialSuccess checkingBalancePartialSuccess = new CheckingBalancePartialSuccess
{
    PaymentMethod = "paymentMethod4",
    Status = "status8",
    Gateways = new List<Gateway1>
    {
        new Gateway1
        {
            GatewayName = "a55Mandate",
            Status = "failed",
            Error = Gateway1Error.FromError7(
                new Error7
                {
                    Code = "error",
                    Message = "Bank does not provide balance",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                }
            ),
            Balances = new List<Gateway1Balances>
            {

            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    AggregatedBalances = new List<AggregatedBalance>
    {
        new AggregatedBalance
        {
            Currency = "CAD",
            Balance = 1616.76,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

