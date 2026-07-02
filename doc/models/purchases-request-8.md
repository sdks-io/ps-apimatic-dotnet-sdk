
# Purchases Request 8

*This model accepts additional fields of type object.*

## Structure

`PurchasesRequest8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client8`](../../doc/models/client-8.md) | Required | - |
| `Purchase` | [`Purchase7`](../../doc/models/purchase-7.md) | Required | - |
| `ExtraParam` | [`ExtraParam6`](../../doc/models/extra-param-6.md) | Required | - |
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

PurchasesRequest8 purchasesRequest8 = new PurchasesRequest8
{
    Client = new Client8
    {
        Email = "seo2009@test.com",
        StreetAddress = "10 New Burlington Street Apt. 214",
        City = "London",
        FullName = "Test test",
        ZipCode = "W1S 3BE",
        Country = "CA",
        StateCode = "QLD",
        Phone = "+447755564318",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase7
    {
        Currency = "CAD",
        ExpireInMin = "80",
        Products = new List<Product7>
        {
            new Product7
            {
                Name = "test ",
                Price = 100,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ExtraParam = new ExtraParam6
    {
        IsCryptoPurchase = "yes",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "",
    BrandId = "f6aff7d7-bb40-4857-bc84-9b4c8310b043",
    SuccessRedirect = "https://your.redirect.url/getResponse.jsp?success=true",
    PendingRedirect = "https://your.redirect.url/getResponse.jsp?success=true",
    FailureRedirect = "https://your.redirect.url/getResponse.jsp?success=false",
    SuccessCallback = "https://your.success.callback.url",
    FailureCallback = "https://your.success.failure.url",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

