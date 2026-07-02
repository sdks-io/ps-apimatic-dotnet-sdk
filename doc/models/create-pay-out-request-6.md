
# Create Pay Out Request 6

*This model accepts additional fields of type object.*

## Structure

`CreatePayOutRequest6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client7`](../../doc/models/client-7.md) | Required | - |
| `BeneficiaryDetail` | [`BeneficiaryDetail2`](../../doc/models/beneficiary-detail-2.md) | Required | - |
| `Purpose` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `BrandId` | `string` | Required | - |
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

CreatePayOutRequest6 createPayOutRequest6 = new CreatePayOutRequest6
{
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
    BeneficiaryDetail = new BeneficiaryDetail2
    {
        BankAccountName = "Rahul Agarwal",
        BankAccountNumber = "645101511808",
        BankCountryCode = "AT",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "Testing payout",
    Currency = "EUR",
    PayoutMethod = "PAYOUT-BANKTRANSFER",
    Amount = 10,
    BrandId = "f2f689d5-ca86-4514-94b9-f41bcdf857d7",
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

