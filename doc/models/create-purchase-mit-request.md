
# Create Purchase Mit Request

*This model accepts additional fields of type object.*

## Structure

`CreatePurchaseMitRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client80`](../../doc/models/client-80.md) | Required | - |
| `Purchase` | [`Purchase10`](../../doc/models/purchase-10.md) | Required | - |
| `MerchantRef` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `PaymentType` | `string` | Required | - |
| `MandateId` | `string` | Required | - |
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

CreatePurchaseMitRequest createPurchaseMitRequest = new CreatePurchaseMitRequest
{
    Client = new Client80
    {
        CustomerId = "685f870cf3435a2d5b35ee08",
        Email = "abby.aadeniran@gmail.com",
        Phone = "+44 07932665877",
        FullName = "Navya Jain",
        StreetAddress = "Flat 61 Priory Court Romford RM7 0FY",
        Country = "GB",
        City = "London",
        ZipCode = "234567",
        StateCode = "LO",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase10
    {
        Currency = "USD",
        Products = new List<Product7>
        {
            new Product7
            {
                Name = "test",
                Price = 1,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantRef = "{{your-merchant-ref}}",
    BrandId = "{{merchant_brand_id}}",
    PaymentType = "recurring",
    MandateId = "{{mandate-id}}",
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

