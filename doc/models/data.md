
# Data

*This model accepts additional fields of type object.*

## Structure

`Data`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Content` | [`List<Content>`](../../doc/models/content.md) | Required | - |
| `CurrentPage` | `int` | Required | - |
| `PageSize` | `int` | Required | - |
| `TotalElements` | `int` | Required | - |
| `TotalPages` | `int` | Required | - |
| `First` | `bool` | Required | - |
| `Last` | `bool` | Required | - |
| `HasNext` | `bool` | Required | - |
| `HasPrevious` | `bool` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Data data = new Data
{
    Content = new List<Content>
    {
        new Content
        {
            TransactionId = "69e2146828bea6ca2e31bc85",
            Status = "paid",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Content
        {
            TransactionId = "69e20fd928bea6ca2e31b17c",
            Status = "paid",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    CurrentPage = 1,
    PageSize = 2,
    TotalElements = 95,
    TotalPages = 48,
    First = true,
    Last = false,
    HasNext = true,
    HasPrevious = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

