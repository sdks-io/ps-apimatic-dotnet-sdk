
# Purchase 16

*This model accepts additional fields of type object.*

## Structure

`Purchase16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | - |
| `Products` | [`List<Product16>`](../../doc/models/product-16.md) | Required | - |
| `Total` | `int` | Required | - |
| `Language` | `string` | Required | - |
| `TotalFormatted` | `int` | Required | - |
| `Timezone` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase16 purchase16 = new Purchase16
{
    Currency = "USD",
    Products = new List<Product16>
    {
        new Product16
        {
            Price = 10,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Total = 10,
    Language = "en",
    TotalFormatted = 1,
    Timezone = "MIT",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

