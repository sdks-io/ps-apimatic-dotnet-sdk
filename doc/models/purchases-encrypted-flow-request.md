
# Purchases Encrypted Flow Request

*This model accepts additional fields of type object.*

## Structure

`PurchasesEncryptedFlowRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client52`](../../doc/models/client-52.md) | Required | - |
| `Purchase` | [`Purchase`](../../doc/models/purchase.md) | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam2`](../../doc/models/extra-param-2.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchasesEncryptedFlowRequest purchasesEncryptedFlowRequest = new PurchasesEncryptedFlowRequest
{
    Client = new Client52
    {
        CustomerId = "NA",
        Email = "himanshu1@paysecure.net",
        FullName = "OpHM",
        DateOfBirth = "1800-01-01",
        StreetAddress = "SB-124",
        Country = "BR",
        City = "DLJPR",
        ZipCode = "110001",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        StateCode = "DL",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase
    {
        Currency = "EUR",
        Products = new List<Product>
        {
            new Product
            {
                Name = "e-commerce",
                Price = "10",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "GOOGLEPAY",
    BrandId = "f1764688-d991-481b-be63-9ee7f33dcd31",
    SuccessRedirect = "https://google.com/",
    PendingRedirect = "https://paysecure.net",
    FailureRedirect = "https://facebook.com/",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ExtraParam = new ExtraParam2
    {
        GooglepayParam = new GooglepayParam
        {
            GoogleMerchantId = "merchant:1234567890",
            GooglepayEncryptedPayload = "{\"signature\":\"MEUCIQC...\",\"intermediateSigningKey\":{...},\"protocolVersion\":\"ECv2\",\"signedMessage\":\"{...}\"}",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

