
# Gateway

*This model accepts additional fields of type object.*

## Structure

`Gateway`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GatewayName` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Error` | `string` | Required | - |
| `Balances` | [`List<Balance>`](../../doc/models/balance.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Gateway gateway = new Gateway
{
    GatewayName = "payhost",
    Status = "success",
    Error = "error4",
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
};
```

