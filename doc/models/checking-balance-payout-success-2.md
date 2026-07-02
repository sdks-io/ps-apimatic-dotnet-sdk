
# Checking Balance Payout Success 2

*This model accepts additional fields of type object.*

## Structure

`CheckingBalancePayoutSuccess2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Gateways` | [`List<Gateway>`](../../doc/models/gateway.md) | Required | - |
| `AggregatedBalances` | [`List<AggregatedBalance>`](../../doc/models/aggregated-balance.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

CheckingBalancePayoutSuccess2 checkingBalancePayoutSuccess2 = new CheckingBalancePayoutSuccess2
{
    PaymentMethod = "PAYOUT-INTERAC-ETRANSFER",
    Status = "success",
    Gateways = new List<Gateway>
    {
        new Gateway
        {
            GatewayName = "payhost",
            Status = "success",
            Error = "error8",
            Balances = new List<Balance>
            {
                new Balance
                {
                    Currency = "CAD",
                    BalanceProp = 808.38,
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                new Balance
                {
                    Currency = "USD",
                    BalanceProp = 803.38,
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Gateway
        {
            GatewayName = "choicepaypg",
            Status = "success",
            Error = "error8",
            Balances = new List<Balance>
            {
                new Balance
                {
                    Currency = "CAD",
                    BalanceProp = 808.38,
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                new Balance
                {
                    Currency = "USD",
                    BalanceProp = 808.38,
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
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
        new AggregatedBalance
        {
            Currency = "USD",
            Balance = 1611.76,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

