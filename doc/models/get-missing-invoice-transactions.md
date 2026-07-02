
# Get Missing Invoice Transactions

*This model accepts additional fields of type object.*

## Structure

`GetMissingInvoiceTransactions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data11`](../../doc/models/data-11.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

GetMissingInvoiceTransactions getMissingInvoiceTransactions = new GetMissingInvoiceTransactions
{
    Status = "success",
    Data = new Data11
    {
        Transactions = new List<Transaction>
        {
            new Transaction
            {
                TransactionId = "69d79150aa6d618c9b4e5da1",
                Amount = 1,
                Currency = "GBP",
                CreatedDate = 1775735120,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Transaction
            {
                TransactionId = "69d627aafbb9070a716e284b",
                Amount = 1,
                Currency = "GBP",
                CreatedDate = 1775642538,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Transaction
            {
                TransactionId = "69d6277afbb9070a716e252b",
                Amount = 1,
                Currency = "GBP",
                CreatedDate = 1775642490,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Transaction
            {
                TransactionId = "69cced964235594c815952fc",
                Amount = 1,
                Currency = "GBP",
                CreatedDate = 1775037848,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Pagination = new Pagination
        {
            CurrentPage = 1,
            PageSize = 4,
            TotalElements = 6,
            TotalPages = 2,
            First = true,
            Last = false,
            HasNext = true,
            HasPrevious = false,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Missing invoice transactions fetched successfully",
    ReqId = "123456",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

