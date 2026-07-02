
# Pagination

*This model accepts additional fields of type object.*

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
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

Pagination pagination = new Pagination
{
    CurrentPage = 1,
    PageSize = 30,
    TotalElements = 44,
    TotalPages = 2,
    First = true,
    Last = false,
    HasNext = true,
    HasPrevious = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

