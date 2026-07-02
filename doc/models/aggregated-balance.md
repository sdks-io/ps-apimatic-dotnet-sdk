
# Aggregated Balance

*This model accepts additional fields of type object.*

## Structure

`AggregatedBalance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | - |
| `Balance` | `double` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

AggregatedBalance aggregatedBalance = new AggregatedBalance
{
    Currency = "CAD",
    Balance = 1616.76,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

