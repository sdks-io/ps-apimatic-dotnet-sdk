
# Get Success Status 3

*This model accepts additional fields of type object.*

## Structure

`GetSuccessStatus3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client17`](../../doc/models/client-17.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `BeneficiaryDetail` | [`BeneficiaryDetail6`](../../doc/models/beneficiary-detail-6.md) | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `ViewedOn` | `int` | Required | - |
| `Currency` | `string` | Required | - |
| `PaymentOn` | `int` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

GetSuccessStatus3 getSuccessStatus3 = new GetSuccessStatus3
{
    PayoutId = "66838ae86d41e41c10a8656d",
    Client = new Client17
    {
        Email = "Yogesh@gmail.com",
        Country = "CA",
        Phone = "766533230591",
        FullName = "Test Person-uk",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1719896808,
    PayoutMethod = "PAYOUT-UPI",
    BeneficiaryDetail = new BeneficiaryDetail6
    {
        Upi = "charles.babbage@okhdfc",
        TransferType = "UPI",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmountUnit = "MAJOR",
    Amount = 10,
    ErrorMsg = "",
    Purpose = "test payout",
    CreatedOn = 1719896808,
    MerchantRef = "66838ae86d41e41c10a8656d",
    MerchantName = "newMerchant777",
    Status = "PAYOUT_IN_PROCESS",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1719896808,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payout_in_process",
            Timestamp = 1719896810,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1719900796,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1719900796,
    Currency = "INR",
    PaymentOn = 0,
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

