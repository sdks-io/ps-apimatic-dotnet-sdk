
# Bulk Update Invoice No Request

*This model accepts additional fields of type object.*

## Structure

`BulkUpdateInvoiceNoRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionId` | `string` | Required | - |
| `InvoiceNo` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

BulkUpdateInvoiceNoRequest bulkUpdateInvoiceNoRequest = new BulkUpdateInvoiceNoRequest
{
    TransactionId = "69cceeba4235594c8159559f",
    InvoiceNo = "inv123",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

