
# Product 17

*This model accepts additional fields of type object.*

## Structure

`Product17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Price` | `double` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Product17 product17 = new Product17
{
    Price = 10,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

