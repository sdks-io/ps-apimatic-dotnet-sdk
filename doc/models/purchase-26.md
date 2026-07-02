
# Purchase 26

*This model accepts additional fields of type object.*

## Structure

`Purchase26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | - |
| `Products` | [`List<Product2>`](../../doc/models/product-2.md) | Required | - |
| `Total` | `int` | Required | - |
| `Language` | `string` | Required | - |
| `Notes` | `string` | Required | - |
| `Debt` | `int` | Required | - |
| `TotalFormatted` | `int` | Required | - |
| `ExpireInMin` | `string` | Required | - |
| `TaxAmount` | `int` | Required | - |
| `TaxPercent` | `int` | Required | - |
| `RequestClientDetails` | `List<string>` | Required | - |
| `EmailMessage` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase26 purchase26 = new Purchase26
{
    Currency = "MXN",
    Products = new List<Product2>
    {
        new Product2
        {
            Name = "dk",
            Quantity = 1,
            Price = 100,
            Discount = 0,
            TaxPercent = "0.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Total = 100,
    Language = "en",
    Notes = "",
    Debt = 0,
    TotalFormatted = 1,
    ExpireInMin = "4320",
    TaxAmount = 0,
    TaxPercent = 0,
    RequestClientDetails = new List<string>
    {

    },
    EmailMessage = "",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

