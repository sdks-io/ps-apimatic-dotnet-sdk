
# Payment

*This model accepts additional fields of type object.*

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsOutgoing` | `bool` | Required | - |
| `PaymentType` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `Currency` | `string` | Required | - |
| `NetAmount` | `int` | Required | - |
| `FeeAmount` | `double` | Required | - |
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

Payment payment = new Payment
{
    IsOutgoing = false,
    PaymentType = "PURCHASE",
    Amount = 9,
    Currency = "USD",
    NetAmount = 9,
    FeeAmount = 10.2591,
    PendingAmount = 0,
    PendingUnfreezeOn = "pending_unfreeze_on2",
    Description = "",
    PaidOn = 1690295205,
    RemotePaidOn = 1690295205,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

