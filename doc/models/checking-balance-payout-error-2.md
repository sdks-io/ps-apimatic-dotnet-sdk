
# Checking Balance Payout Error 2

*This model accepts additional fields of type object.*

## Structure

`CheckingBalancePayoutError2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Gateways` | [`List<Gateway2>`](../../doc/models/gateway-2.md) | Required | - |
| `AggregatedBalances` | `List<string>` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

CheckingBalancePayoutError2 checkingBalancePayoutError2 = new CheckingBalancePayoutError2
{
    PaymentMethod = "PAYOUT-INTERAC",
    Status = "failed",
    Gateways = new List<Gateway2>
    {
        new Gateway2
        {
            GatewayName = "payhost",
            Status = "failed",
            Error = new Error
            {
                Message = "Bank does not provide balance",
                Code = "error",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Balances = new List<string>
            {

            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    AggregatedBalances = new List<string>
    {

    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

