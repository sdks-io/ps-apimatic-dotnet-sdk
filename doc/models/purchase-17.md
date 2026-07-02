
# Purchase 17

*This model accepts additional fields of type object.*

## Structure

`Purchase17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | - |
| `Products` | [`List<Product17>`](../../doc/models/product-17.md) | Required | - |
| `Total` | `double` | Required | - |
| `Language` | `string` | Required | - |
| `TotalFormatted` | `double` | Required | - |
| `Timezone` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase17 purchase17 = new Purchase17
{
    Currency = "USD",
    Products = new List<Product17>
    {
        new Product17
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

