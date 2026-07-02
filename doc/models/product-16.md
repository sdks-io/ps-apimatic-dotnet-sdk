
# Product 16

*This model accepts additional fields of type object.*

## Structure

`Product16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Price` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Product16 product16 = new Product16
{
    Price = 10,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

