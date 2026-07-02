
# Extra Param

*This model accepts additional fields of type object.*

## Structure

`ExtraParam`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardNumber` | `string` | Required | - |
| `CardHolderName` | `string` | Required | - |
| `ExpiryYear` | `string` | Required | - |
| `ExpiryMonth` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam extraParam = new ExtraParam
{
    CardNumber = "5431240006334004",
    CardHolderName = "Rahul Agarwal",
    ExpiryYear = "2030",
    ExpiryMonth = "11",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

