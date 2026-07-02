
# Data 16

*This model accepts additional fields of type object.*

## Structure

`Data16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Country` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `AccountNo` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Data16 data16 = new Data16
{
    Country = "AE",
    Currency = "GBP",
    Status = "pending",
    AccountNo = "GC-AE-GBP-20260506-980-CED9D5",
    CreatedOn = 1778074623,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

