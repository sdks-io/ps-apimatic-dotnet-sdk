
# Data 18

*This model accepts additional fields of type object.*

## Structure

`Data18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UpdatedCount` | `int` | Required | - |
| `SkippedTransactionIds` | `List<string>` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Data18 data18 = new Data18
{
    UpdatedCount = 1,
    SkippedTransactionIds = new List<string>
    {
        "temp",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

