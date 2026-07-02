
# Whitelist Upload Success

*This model accepts additional fields of type object.*

## Structure

`WhitelistUploadSuccess`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalRecords` | `int` | Required | - |
| `TotalApproved` | `int` | Required | - |
| `Status` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

WhitelistUploadSuccess whitelistUploadSuccess = new WhitelistUploadSuccess
{
    TotalRecords = 3,
    TotalApproved = 3,
    Status = "success",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

