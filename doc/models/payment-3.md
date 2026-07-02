
# Payment 3

*This model accepts additional fields of type object.*

## Structure

`Payment3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsOutgoing` | `bool` | Required | - |
| `PaymentType` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `Currency` | `string` | Required | - |
| `NetAmount` | `double` | Required | - |
| `FeeAmount` | `double` | Required | - |
| `PendingAmount` | `double` | Required | - |
| `PendingUnfreezeOn` | `string` | Required | - |
| `Description` | `string` | Required | - |
| `PaidOn` | `int` | Required | - |
| `RemotePaidOn` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Payment3 payment3 = new Payment3
{
    IsOutgoing = false,
    PaymentType = "PURCHASE",
    Amount = 1,
    Currency = "CAD",
    NetAmount = 1,
    FeeAmount = 0,
    PendingAmount = 0,
    PendingUnfreezeOn = "pending_unfreeze_on6",
    Description = "",
    PaidOn = 1743769855,
    RemotePaidOn = 1743769855,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

