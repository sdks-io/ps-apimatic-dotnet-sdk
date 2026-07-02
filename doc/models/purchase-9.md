
# Purchase 9

*This model accepts additional fields of type object.*

## Structure

`Purchase9`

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
| `RequestClientDetails` | `List<string>` | Required | - |
| `EmailMessage` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase9 purchase9 = new Purchase9
{
    Currency = "CAD",
    Products = new List<Product2>
    {
        new Product2
        {
            Name = "test",
            Quantity = 1,
            Price = 1,
            Discount = 0,
            TaxPercent = "0.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Total = 2,
    Language = "en",
    Notes = "",
    Debt = 0,
    TotalFormatted = 1,
    ExpireInMin = "43200",
    RequestClientDetails = new List<string>
    {

    },
    EmailMessage = "",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

