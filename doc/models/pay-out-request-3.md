
# Pay Out Request 3

*This model accepts additional fields of type object.*

## Structure

`PayOutRequest3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client7`](../../doc/models/client-7.md) | Required | - |
| `Purpose` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam25`](../../doc/models/extra-param-25.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayOutRequest3 payOutRequest3 = new PayOutRequest3
{
    Client = new Client7
    {
        Email = "rahul@gmail.com",
        Country = "GB",
        City = "London",
        StateCode = "QLD",
        FullName = "Rahul Jain",
        StreetAddress = "10 New Burlington Street Apt. 214",
        ZipCode = "W1S 3BE",
        Phone = "+44 9876543210",
        Gender = "M",
        DateOfBirth = "1970-07-10",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "Testing cards payout",
    Currency = "GBP",
    MerchantRef = "YOUR ORDER ID",
    PayoutMethod = "PAYOUT-CARDS",
    Amount = 100,
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ExtraParam = new ExtraParam25
    {
        TokenReference = "token_ref",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

