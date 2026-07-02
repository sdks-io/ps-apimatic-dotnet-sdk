
# Create Purchase Request

*This model accepts additional fields of type object.*

## Structure

`CreatePurchaseRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client7`](../../doc/models/client-7.md) | Required | - |
| `Purchase` | [`Purchase10`](../../doc/models/purchase-10.md) | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

CreatePurchaseRequest createPurchaseRequest = new CreatePurchaseRequest
{
    Client = new Client7
    {
        Email = "ashishm.21190@gmail.com",
        Country = "CA",
        City = "London",
        StateCode = "QLD",
        FullName = "Test test",
        StreetAddress = "10 New Burlington Street Apt. 214",
        ZipCode = "W1S 3BE",
        Phone = "+447755564318",
        Gender = "MALE",
        DateOfBirth = "1970-07-10",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase10
    {
        Currency = "CAD",
        Products = new List<Product7>
        {
            new Product7
            {
                Name = "test ",
                Price = 1,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "INTERAC-REQUEST-MONEY",
    BrandId = "0cea7af3-23b2-4278-ab94-acf4076cbee4",
    SuccessRedirect = "https://your.redirect.url/getResponse",
    FailureRedirect = "https://your.redirect.url/getResponse",
    SuccessCallback = "https://your.success.callback.url",
    FailureCallback = "https://your.success.failure.url",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

