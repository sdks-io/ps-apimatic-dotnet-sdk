
# Pay Out Request 1

*This model accepts additional fields of type object.*

## Structure

`PayOutRequest1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client8`](../../doc/models/client-8.md) | Required | - |
| `BeneficiaryDetail` | [`BeneficiaryDetail1`](../../doc/models/beneficiary-detail-1.md) | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `Currency` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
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

PayOutRequest1 payOutRequest1 = new PayOutRequest1
{
    Client = new Client8
    {
        Email = "customer141@gmail.com",
        StreetAddress = "Vaishali Nagar",
        City = "Jaipur",
        FullName = "Rahul Jain",
        ZipCode = "302018",
        Country = "IN",
        StateCode = "RJ",
        Phone = "+91 9634088651",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BeneficiaryDetail = new BeneficiaryDetail1
    {
        BankAccountName = "Rahul Jain",
        BankAccountNumber = "123456789012",
        IfscCode = "HDFC021212",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PayoutMethod = "Payout-BANKTRANSFER",
    BrandId = "{{merchant_brand_id}}",
    Amount = 100,
    Currency = "INR",
    Purpose = "payout for testing",
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

