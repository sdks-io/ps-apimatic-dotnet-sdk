
# Purchases Request 3

*This model accepts additional fields of type object.*

## Structure

`PurchasesRequest3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client8`](../../doc/models/client-8.md) | Required | - |
| `Purchase` | [`Purchase10`](../../doc/models/purchase-10.md) | Required | - |
| `PaymentMethod` | `string` | Required | - |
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
using System.Collections.Generic;

PurchasesRequest3 purchasesRequest3 = new PurchasesRequest3
{
    Client = new Client8
    {
        Email = "DEEPAKDEEPAKSINGHAL@gmail.com",
        StreetAddress = "10 New Burlington Street Apt. 214",
        City = "London",
        FullName = "Test test",
        ZipCode = "W1S 3BE",
        Country = "EG",
        StateCode = "QLD",
        Phone = "+447755564318",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase10
    {
        Currency = "EGP",
        Products = new List<Product7>
        {
            new Product7
            {
                Name = "test ",
                Price = 10,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "FawryPay",
    BrandId = "{{brand_id}}",
    SuccessRedirect = "https://your.success.redirect.com/getResponse.jsp?success=true",
    PendingRedirect = "https://staging.paysecure.net/getResponse.jsp?success=true",
    FailureRedirect = "https://your.failure.redirect.com/getResponse.jsp?success=false",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

