
# Success 5

*This model accepts additional fields of type object.*

## Structure

`Success5`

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
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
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

Success5 success5 = new Success5
{
    PayoutId = "670cb200fcc7f4706acb6759",
    Client = new Client17
    {
        Email = "ashishm.21190@gmail.com",
        Country = "CA",
        Phone = "+14377717874",
        FullName = "Ashish Mistry",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1728885248,
    PayoutMethod = "PAYOUT-INTERAC-REQUEST-MONEY",
    AmountUnit = "MAJOR",
    Amount = 1,
    ErrorMsg = "",
    Purpose = "test payout",
    CreatedOn = 1728885248,
    MerchantRef = "670cb200fcc7f4706acb6759",
    Status = "PAYOUT_IN_PROCESS",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1728885248,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payout_in_process",
            Timestamp = 1728885253,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "CAD",
    PaymentOn = 0,
    PayOutDetails = new PayOutDetails1
    {
        EmailAddress = "ashishm.21190@gmail.com",
        SecretQa = "q670200747066759362",
        SecretAnswer = "a670200747066759362",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SuccessCallback = "https://webhook.site/d7660184-d724-480c-bad0-cf0480f5518e",
    FailureCallback = "https://webhook.site/d7660184-d724-480c-bad0-cf0480f5518e",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

