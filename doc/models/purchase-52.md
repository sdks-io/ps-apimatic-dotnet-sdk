
# Purchase 52

*This model accepts additional fields of type object.*

## Structure

`Purchase52`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Products` | [`List<Product>`](../../doc/models/product.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Purchase52 purchase52 = new Purchase52
{
    Products = new List<Product>
    {
        new Product
        {
            Name = "Apple",
            Price = "10",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

