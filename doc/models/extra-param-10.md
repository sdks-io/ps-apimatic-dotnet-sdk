
# Extra Param 10

*This model accepts additional fields of type object.*

## Structure

`ExtraParam10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Param1` | `string` | Required | - |
| `Param2` | `string` | Required | - |
| `Param3` | `string` | Required | - |
| `Param4` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam10 extraParam10 = new ExtraParam10
{
    Param1 = "value1",
    Param2 = "value2",
    Param3 = "value3",
    Param4 = "value4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

