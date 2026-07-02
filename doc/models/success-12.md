
# Success 12

*This model accepts additional fields of type object.*

## Structure

`Success12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client46`](../../doc/models/client-46.md) | Required | - |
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
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `RedirectType` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success12 success12 = new Success12
{
    PayoutId = "683d778dc74d23074a56ea94",
    Client = new Client46
    {
        CustomerId = "NA",
        Email = "ashishm.21190@gmail.com",
        Phone = "+14377717874",
        FullName = "MARCO ANTONIO FERNANDEZ RAMIREZ",
        Country = "MX",
        SpeiClabe = "012180027944986155",
        StateCode = "test",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1748858765,
    PayoutMethod = "PAYOUT-SPEI",
    AmountUnit = "MAJOR",
    Amount = 20,
    ErrorMsg = "",
    Purpose = "test payout",
    CreatedOn = 1748858765,
    MerchantRef = "683d778dc74d23074a56ea94",
    Status = "paid",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1748858765,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1748858765,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "MXN",
    PaymentOn = 0,
    TaxAmount = 0,
    TaxPercent = 0,
    SuccessRedirect = "https://test.com/getResponse.jsp?success=true",
    FailureRedirect = "https://test.com/getResponse.jsp?success=false",
    RedirectType = "GET",
    SuccessCallback = "https://test1.com",
    FailureCallback = "https://test2.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

