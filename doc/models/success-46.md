
# Success 46

*This model accepts additional fields of type object.*

## Structure

`Success46`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardLastFour` | `string` | Required | - |
| `TokenReference` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Success46 success46 = new Success46
{
    CardLastFour = "1003",
    TokenReference = "token_2bcf691f0f0347d6bcb38118d1bb31d5",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

