
# Success 29

*This model accepts additional fields of type object.*

## Structure

`Success29`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client86`](../../doc/models/client-86.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `BeneficiaryDetail` | [`BeneficiaryDetail4`](../../doc/models/beneficiary-detail-4.md) | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `Currency` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success29 success29 = new Success29
{
    PayoutId = "65ffadb4c1c83822903a9205",
    Client = new Client86
    {
        Email = "customer141@email.uk",
        FullName = "Test Person-uk",
        StreetAddress = "Random city address",
        Country = "SG",
        City = "Singapore",
        ZipCode = "123456",
        StateCode = "test",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1711254964,
    PayoutMethod = "Payout-BANKTRANSFER",
    BeneficiaryDetail = new BeneficiaryDetail4
    {
        BankName = "DBS Bank",
        BankAccountName = "test test",
        BankAccountCurrency = "SGD",
        BankAccountNumber = "12345640",
        BankCountryCode = "SG",
        SwiftCode = "DBSSSGSG",
        RoutingParam = new RoutingParam
        {
            BankCode = "897678",
            BankBranchCode = "888",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmountUnit = "MAJOR",
    Amount = 1000,
    ErrorMsg = "Currency Account has insufficient balance.",
    Purpose = "test payout",
    CreatedOn = 1711254972,
    MerchantRef = "65ffadb4c1c83822903a9205",
    Status = "ERROR",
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
            Status = "error",
            Timestamp = 1711254972,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "USD",
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

