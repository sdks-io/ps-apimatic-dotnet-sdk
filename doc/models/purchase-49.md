
# Purchase 49

*This model accepts additional fields of type object.*

## Structure

`Purchase49`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | - |
| `Products` | [`List<Product49>`](../../doc/models/product-49.md) | Required | - |
| `Total` | `double` | Required | - |
| `Language` | `string` | Required | - |
| `Notes` | `string` | Required | - |
| `Debt` | `int` | Required | - |
| `TotalFormatted` | `int` | Required | - |
| `TaxAmount` | `int` | Required | - |
| `TaxPercent` | `int` | Required | - |
| `RequestClientDetails` | `List<string>` | Required | - |
| `Timezone` | `string` | Required | - |
| `EmailMessage` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase49 purchase49 = new Purchase49
{
    Currency = "USD",
    Products = new List<Product49>
    {
        new Product49
        {
            Name = "product name",
            Quantity = 1,
            Price = 5.86,
            Discount = 0,
            TaxPercent = "0.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Total = 5.86,
    Language = "en",
    Notes = "",
    Debt = 0,
    TotalFormatted = 1,
    TaxAmount = 0,
    TaxPercent = 0,
    RequestClientDetails = new List<string>
    {

    },
    Timezone = "Asia/Hong_Kong",
    EmailMessage = "",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

