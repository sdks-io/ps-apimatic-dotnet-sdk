
# Payment 4

*This model accepts additional fields of type object.*

## Structure

`Payment4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsOutgoing` | `bool` | Required | - |
| `PaymentType` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `Currency` | `string` | Required | - |
| `NetAmount` | `int` | Required | - |
| `FeeAmount` | `int` | Required | - |
| `PendingAmount` | `int` | Required | - |
| `PendingUnfreezeOn` | `string` | Required | - |
| `Description` | `string` | Required | - |
| `PaidOn` | `int` | Required | - |
| `RemotePaidOn` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Payment4 payment4 = new Payment4
{
    IsOutgoing = false,
    PaymentType = "PURCHASE",
    Amount = 1,
    Currency = "CAD",
    NetAmount = 1,
    FeeAmount = 0,
    PendingAmount = 0,
    PendingUnfreezeOn = "pending_unfreeze_on8",
    Description = "",
    PaidOn = 1737549663,
    RemotePaidOn = 1737549663,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

