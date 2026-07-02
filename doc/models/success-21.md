
# Success 21

*This model accepts additional fields of type object.*

## Structure

`Success21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client80`](../../doc/models/client-80.md) | Required | - |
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
| `TaxAmount` | `double` | Required | - |
| `TaxPercent` | `double` | Required | - |
| `RedirectType` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam13`](../../doc/models/extra-param-13.md) | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success21 success21 = new Success21
{
    PayoutId = "685faaf0b93cc30dd78957c6",
    Client = new Client80
    {
        CustomerId = "685fa7d7b93cc30dd78956c1",
        Email = "rahul+7@paysecure.net",
        Phone = "+918839471520",
        FullName = "Rahul Agarwal",
        StreetAddress = "Vaishali Jaipur",
        Country = "FR",
        City = "jaipur",
        ZipCode = "202020",
        StateCode = "RA",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1751100145,
    PayoutMethod = "PAYOUT-VIRTUAL-CARDS",
    AmountUnit = "MAJOR",
    Amount = 5,
    ErrorMsg = "",
    Purpose = "payout to test",
    CreatedOn = 1751100145,
    MerchantRef = "685faaf0b93cc30dd78957c6",
    Status = "PAID",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1751100145,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1751100145,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "EUR",
    PaymentOn = 1751100145,
    TaxAmount = 0,
    TaxPercent = 0,
    RedirectType = "POST",
    ExtraParam = new ExtraParam13
    {
        ProductType = "HOTAC",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

