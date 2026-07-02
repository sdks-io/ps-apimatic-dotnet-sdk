
# Payment 17

*This model accepts additional fields of type object.*

## Structure

`Payment17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsOutgoing` | `bool` | Required | - |
| `PaymentType` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `Currency` | `string` | Required | - |
| `NetAmount` | `double` | Required | - |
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

Payment17 payment17 = new Payment17
{
    IsOutgoing = false,
    PaymentType = "PURCHASE",
    Amount = 5.86,
    Currency = "USD",
    NetAmount = 5.86,
    FeeAmount = 0,
    PendingAmount = 0,
    PendingUnfreezeOn = "pending_unfreeze_on6",
    Description = "",
    PaidOn = 1752485524,
    RemotePaidOn = 1752485524,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

