
# Get Global Accounts

*This model accepts additional fields of type object.*

## Structure

`GetGlobalAccounts`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`List<Data16>`](../../doc/models/data-16.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

GetGlobalAccounts getGlobalAccounts = new GetGlobalAccounts
{
    Status = "success",
    Data = new List<Data16>
    {
        new Data16
        {
            Country = "FR",
            Currency = "GBP",
            Status = "pending",
            AccountNo = "GC-FR-GBP-20260409-980-FE2004",
            CreatedOn = 1775732111,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Data16
        {
            Country = "AE",
            Currency = "AED",
            Status = "active",
            AccountNo = "GC-AE-AED-20260504-980-54FA8D",
            CreatedOn = 1777887002,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Data16
        {
            Country = "AE",
            Currency = "GBP",
            Status = "pending",
            AccountNo = "GC-AE-GBP-20260506-980-CED9D5",
            CreatedOn = 1778074623,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Message = "Global collection fetched successfully",
    ReqId = "12331",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

