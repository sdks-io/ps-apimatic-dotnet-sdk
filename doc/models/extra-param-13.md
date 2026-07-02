
# Extra Param 13

*This model accepts additional fields of type object.*

## Structure

`ExtraParam13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductType` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam13 extraParam13 = new ExtraParam13
{
    ProductType = "WELFARE",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

