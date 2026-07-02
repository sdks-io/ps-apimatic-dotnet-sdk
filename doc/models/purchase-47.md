
# Purchase 47

*This model accepts additional fields of type object.*

## Structure

`Purchase47`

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

Purchase47 purchase47 = new Purchase47
{
    Currency = "AUD",
    Products = new List<Product2>
    {
        new Product2
        {
            Name = "test",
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
    TaxAmount = 0,
    TaxPercent = 0,
    RequestClientDetails = new List<string>
    {

    },
    Timezone = "MIT",
    EmailMessage = "",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

