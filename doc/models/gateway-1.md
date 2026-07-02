
# Gateway 1

*This model accepts additional fields of type object.*

## Structure

`Gateway1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GatewayName` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Error` | [`Gateway1Error`](../../doc/models/containers/gateway-1-error.md) | Required | This is a container for one-of cases. |
| `Balances` | [`List<Gateway1Balances>`](../../doc/models/containers/gateway-1-balances.md) | Required | This is List of a container for one-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Models.Containers;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Gateway1 gateway1 = new Gateway1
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
};
```

