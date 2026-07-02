
# Gateway 2

*This model accepts additional fields of type object.*

## Structure

`Gateway2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GatewayName` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Error` | [`Error`](../../doc/models/error.md) | Required | - |
| `Balances` | `List<string>` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Gateway2 gateway2 = new Gateway2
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
};
```

