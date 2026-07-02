
# Success 23

*This model accepts additional fields of type object.*

## Structure

`Success23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client7`](../../doc/models/client-7.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `BeneficiaryDetail` | [`BeneficiaryDetail3`](../../doc/models/beneficiary-detail-3.md) | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `Currency` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success23 success23 = new Success23
{
    PayoutId = "65ffadb4c1c83822903a9205",
    Client = new Client7
    {
        Email = "rahul@gmail.com",
        Country = "DE",
        City = "Zurich",
        StateCode = "QLD",
        FullName = "Test test",
        StreetAddress = "10 New Burlington Street Apt. 214",
        ZipCode = "W1S 3BE",
        Phone = "+448839471521",
        Gender = "M",
        DateOfBirth = "1970-07-10",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1711254964,
    PayoutMethod = "Payout-BANKTRANSFER",
    BeneficiaryDetail = new BeneficiaryDetail3
    {
        BankAccountName = "Rahul Agarwal",
        BankAccountNumber = "645101511808",
        BankName = "ICICI Bank",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmountUnit = "MAJOR",
    Amount = 10,
    ErrorMsg = "Currency Account has insufficient balance.",
    Purpose = "test payout",
    CreatedOn = 1711254972,
    MerchantRef = "65ffadb4c1c83822903a9205",
    Status = "PAID",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1711254964,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1711254972,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "EUR",
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

