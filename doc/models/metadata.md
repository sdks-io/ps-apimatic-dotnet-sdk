
# Metadata

*This model accepts additional fields of type object.*

## Structure

`Metadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HasSubtransactions` | `bool` | Required | - |
| `TotalSubtransactions` | `int` | Required | - |
| `TransactionHierarchyLevel` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Metadata metadata = new Metadata
{
    HasSubtransactions = false,
    TotalSubtransactions = 0,
    TransactionHierarchyLevel = "parent",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

