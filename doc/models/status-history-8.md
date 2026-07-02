
# Status History 8

*This model accepts additional fields of type object.*

## Structure

`StatusHistory8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Timestamp` | `int` | Required | - |
| `UpdatedBy` | `string` | Required | - |
| `PaidReason` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

StatusHistory8 statusHistory8 = new StatusHistory8
{
    Type = "Status",
    Status = "created",
    Timestamp = 1775047222,
    UpdatedBy = "updatedBy6",
    PaidReason = "paidReason6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

