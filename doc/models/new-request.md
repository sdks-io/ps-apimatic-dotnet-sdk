
# New Request

*This model accepts additional fields of type object.*

## Structure

`NewRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client68`](../../doc/models/client-68.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `Currency` | `string` | Required | - |
| `PaymentOn` | `int` | Required | - |
| `TaxAmount` | `int` | Required | - |
| `TaxPercent` | `int` | Required | - |
| `RedirectType` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

NewRequest newRequest = new NewRequest
{
    PayoutId = "683d6fee57aff00ab5faf3c6",
    Client = new Client68
    {
        CustomerId = "NA",
        Email = "akshayadeepsinghal@gmail.com",
        Phone = "+11111111",
        FullName = "PAYOUT USER",
        Country = "AU",
        StateCode = "test",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1748856814,
    PayoutMethod = "PAYOUT-NEOSURF",
    AmountUnit = "MAJOR",
    Amount = 1,
    ErrorMsg = "",
    Purpose = "test payout",
    CreatedOn = 1748856814,
    MerchantRef = "683d6fee57aff00ab5faf3c6",
    Status = "PAID",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1748856814,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1748856816,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "AUD",
    PaymentOn = 1748856816,
    TaxAmount = 0,
    TaxPercent = 0,
    RedirectType = "POST",
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

