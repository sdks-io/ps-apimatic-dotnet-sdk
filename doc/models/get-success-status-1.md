
# Get Success Status 1

*This model accepts additional fields of type object.*

## Structure

`GetSuccessStatus1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client17`](../../doc/models/client-17.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `int` | Required | - |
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
| `PayOutDetails` | [`PayOutDetails1`](../../doc/models/pay-out-details-1.md) | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

GetSuccessStatus1 getSuccessStatus1 = new GetSuccessStatus1
{
    PayoutId = "670926784600a76f8d8a1b43",
    Client = new Client17
    {
        Email = "ashishm.21190@gmail.com",
        Country = "CA",
        Phone = "+14377717874",
        FullName = "Ashish Mistry",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1728653103,
    PayoutMethod = "PAYOUT-INTERAC-DEBIT",
    AmountUnit = "MAJOR",
    Amount = 1,
    ErrorMsg = "",
    Purpose = "test payout",
    CreatedOn = 1728652920,
    MerchantRef = "670926784600a76f8d8a1b43",
    MerchantName = "Ajay002",
    Status = "PAID",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1728652920,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payout_in_process",
            Timestamp = 1728652924,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1728653103,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1729154507,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1729154507,
    Currency = "CAD",
    PaymentOn = 1728653103,
    PayOutDetails = new PayOutDetails1
    {
        EmailAddress = "ashishm.21190@gmail.com",
        SecretQa = "q6709267846007688143362",
        SecretAnswer = "a6709267846007688143362",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SuccessCallback = "https://webhook.site/d7660184-d724-480c-bad0-cf0480f5518e",
    FailureCallback = "https://webhook.site/d7660184-d724-480c-bad0-cf0480f5518e",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

