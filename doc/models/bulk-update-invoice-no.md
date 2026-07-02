
# Bulk Update Invoice No

*This model accepts additional fields of type object.*

## Structure

`BulkUpdateInvoiceNo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data18`](../../doc/models/data-18.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

BulkUpdateInvoiceNo bulkUpdateInvoiceNo = new BulkUpdateInvoiceNo
{
    Status = "success",
    Data = new Data18
    {
        UpdatedCount = 1,
        SkippedTransactionIds = new List<string>
        {
            "temp",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Bulk invoice update completed",
    ReqId = "abcd",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

