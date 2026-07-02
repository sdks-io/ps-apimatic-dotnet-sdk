
# Purchase 24

*This model accepts additional fields of type object.*

## Structure

`Purchase24`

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
| `ExpireInMin` | `string` | Required | - |
| `RequestClientDetails` | `List<string>` | Required | - |
| `Timezone` | `string` | Required | - |
| `EmailMessage` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase24 purchase24 = new Purchase24
{
    Currency = "INR",
    Products = new List<Product1>
    {
        new Product1
        {
            Name = "test",
            Quantity = 1,
            Price = 10,
            Discount = 0,
            TaxPercent = "0.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Total = 10,
    Language = "en",
    Notes = "",
    Debt = 0,
    TotalFormatted = 1,
    ExpireInMin = "35",
    RequestClientDetails = new List<string>
    {

    },
    Timezone = "MIT",
    EmailMessage = "",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

