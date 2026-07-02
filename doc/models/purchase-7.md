
# Purchase 7

*This model accepts additional fields of type object.*

## Structure

`Purchase7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | - |
| `ExpireInMin` | `string` | Required | - |
| `Products` | [`List<Product7>`](../../doc/models/product-7.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase7 purchase7 = new Purchase7
{
    Currency = "CAD",
    ExpireInMin = "80",
    Products = new List<Product7>
    {
        new Product7
        {
            Name = "test ",
            Price = 100,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

