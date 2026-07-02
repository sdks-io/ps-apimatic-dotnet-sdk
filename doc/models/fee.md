
# Fee

*This model accepts additional fields of type object.*

## Structure

`Fee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `Amount` | [`FeeAmount`](../../doc/models/containers/fee-amount.md) | Required | This is a container for one-of cases. |
| `Currency` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Models.Containers;
using PaysecureApiDocumentationLive.Standard.Utilities;

Fee fee = new Fee
{
    Type = "mdr",
    Amount = FeeAmount.FromPrecision(0),
    Currency = "USD",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

