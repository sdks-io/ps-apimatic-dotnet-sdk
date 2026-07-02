
# Extra Param 6

*This model accepts additional fields of type object.*

## Structure

`ExtraParam6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsCryptoPurchase` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam6 extraParam6 = new ExtraParam6
{
    IsCryptoPurchase = "yes",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

