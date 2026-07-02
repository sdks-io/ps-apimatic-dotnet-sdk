
# Attempt 5

*This model accepts additional fields of type object.*

## Structure

`Attempt5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientIp` | `string` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Successful` | `bool` | Required | - |
| `Country` | `string` | Required | - |
| `ProcessingTime` | `int` | Required | - |
| `Extra` | [`Extra10`](../../doc/models/extra-10.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Attempt5 attempt5 = new Attempt5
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
};
```

