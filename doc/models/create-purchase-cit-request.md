
# Create Purchase Cit Request

*This model accepts additional fields of type object.*

## Structure

`CreatePurchaseCitRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client8`](../../doc/models/client-8.md) | Required | - |
| `Purchase` | [`Purchase`](../../doc/models/purchase.md) | Required | - |
| `MerchantRef` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `PaymentType` | `string` | Required | - |
| `Mandate` | [`Mandate`](../../doc/models/mandate.md) | Required | - |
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

CreatePurchaseCitRequest createPurchaseCitRequest = new CreatePurchaseCitRequest
{
    Client = new Client8
    {
        Email = "rahul@gmail.com",
        StreetAddress = "Flat 61 Priory Court Romford RM7 0FY",
        City = "London",
        FullName = "Rahul Agarwal",
        ZipCode = "234567",
        Country = "GB",
        StateCode = "LO",
        Phone = "+44 07932665877",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase
    {
        Currency = "USD",
        Products = new List<Product>
        {
            new Product
            {
                Name = "product name",
                Price = "1",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantRef = "your-merchant-ref",
    PaymentMethod = "MASTER",
    BrandId = "your-brand-id",
    PaymentType = "mandate",
    Mandate = new Mandate
    {
        MandateMaxAmount = "5000",
        AmountVariability = "Fixed",
        StartDate = "1598965200",
        EndDate = "1914141600",
        Frequency = "MONTHLY",
        Rule = "on",
        MValue = 1,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SuccessRedirect = "https://merchant.com/success",
    PendingRedirect = "https://merchant.com/pending",
    FailureRedirect = "https://merchant.com/failure",
    SuccessCallback = "https://merchant.com/webhook/success",
    FailureCallback = "https://merchant.com/webhook/failure",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

