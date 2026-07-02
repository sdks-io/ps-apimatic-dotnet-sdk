
# Create Session Cit Request

*This model accepts additional fields of type object.*

## Structure

`CreateSessionCitRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `Products` | [`List<Product>`](../../doc/models/product.md) | Required | - |
| `TotalAmount` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `PaymentType` | `string` | Required | - |
| `Mandate` | [`Mandate`](../../doc/models/mandate.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

CreateSessionCitRequest createSessionCitRequest = new CreateSessionCitRequest
{
    CustomerId = "685f870cf3435a2d5b35ee08",
    Currency = "EUR",
    Products = new List<Product>
    {
        new Product
        {
            Name = "Product1",
            Price = "10",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Product
        {
            Name = "Product2",
            Price = "10",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    TotalAmount = "21",
    PaymentMethod = "VISA",
    SuccessRedirect = "https://merchant.com/success",
    PendingRedirect = "https://merchant.com/pending",
    FailureRedirect = "https://merchant.com/failure",
    SuccessCallback = "https://merchant.com/webhook/success",
    FailureCallback = "https://merchant.com/webhook/failure",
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
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

