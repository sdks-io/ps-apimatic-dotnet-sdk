
# Purchase 56

*This model accepts additional fields of type object.*

## Structure

`Purchase56`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | - |
| `Products` | [`List<Product1>`](../../doc/models/product-1.md) | Required | - |
| `Total` | `double` | Required | - |
| `Language` | `string` | Required | - |
| `Notes` | `string` | Required | - |
| `Debt` | `int` | Required | - |
| `TotalFormatted` | `double` | Required | - |
| `TaxAmount` | `double` | Required | - |
| `TaxPercent` | `double` | Required | - |
| `RequestClientDetails` | `List<string>` | Required | - |
| `EmailMessage` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase56 purchase56 = new Purchase56
{
    Currency = "GBP",
    Products = new List<Product1>
    {
        new Product1
        {
            Name = "e-commerce",
            Quantity = 1,
            Price = 10,
            Discount = 0,
            TaxPercent = "0.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Product1
        {
            Name = "retail",
            Quantity = 1,
            Price = 11,
            Discount = 0,
            TaxPercent = "0.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Total = 21,
    Language = "en",
    Notes = "",
    Debt = 0,
    TotalFormatted = 1,
    TaxAmount = 0,
    TaxPercent = 0,
    RequestClientDetails = new List<string>
    {

    },
    EmailMessage = "",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

