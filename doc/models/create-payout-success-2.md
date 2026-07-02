
# Create Payout Success 2

*This model accepts additional fields of type object.*

## Structure

`CreatePayoutSuccess2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client37`](../../doc/models/client-37.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `Currency` | `string` | Required | - |
| `PaymentOn` | `int` | Required | - |
| `PayOutDetails` | [`PayOutDetails3`](../../doc/models/pay-out-details-3.md) | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

CreatePayoutSuccess2 createPayoutSuccess2 = new CreatePayoutSuccess2
{
    PayoutId = "6687d86dde5d5c0feecf7621",
    Client = new Client37
    {
        Email = "test@gmail.com",
        Country = "EG",
        Phone = "9586445444",
        FullName = "Test Person-uk",
        DocumentId = "29206260104051",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1720178797,
    PayoutMethod = "PAYOUT-FAWRYPAY",
    AmountUnit = "MAJOR",
    Amount = 20,
    ErrorMsg = "",
    Purpose = "test payout",
    CreatedOn = 1720178797,
    MerchantRef = "6687d86dde5d5c0feecf7621",
    Status = "PAYOUT_IN_PROCESS",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1720178797,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payout_in_process",
            Timestamp = 1720178799,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "EGP",
    PaymentOn = 0,
    PayOutDetails = new PayOutDetails3
    {
        Instruction = "Please use transaction reference 20514294 with the BTC 77361 at any Fawry store to get cashout within 72 hrs",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

