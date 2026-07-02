
# Data 2

*This model accepts additional fields of type object.*

## Structure

`Data2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionId` | `string` | Required | - |
| `MerchantReference` | `string` | Required | - |
| `CustomerId` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `Currency` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `SessionId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `PaymentFlow` | `string` | Required | - |
| `IssuingBank` | `string` | Required | - |
| `CreatedAt` | `string` | Required | - |
| `ErrorReason` | `string` | Required | - |
| `LastUpdatedAt` | `string` | Required | - |
| `TransactionType` | `string` | Required | - |
| `Fees` | [`List<Fee>`](../../doc/models/fee.md) | Required | - |
| `Metadata` | [`Metadata`](../../doc/models/metadata.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Models.Containers;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Data2 data2 = new Data2
{
    TransactionId = "transaction_id8",
    MerchantReference = "merchant_reference2",
    CustomerId = "customer_id8",
    Amount = 194.12,
    Currency = "currency0",
    Status = "status2",
    SessionId = "session_id2",
    Email = "email6",
    MerchantName = "merchant_name2",
    PaymentMethod = "payment_method0",
    PaymentFlow = "payment_flow4",
    IssuingBank = "issuing_bank0",
    CreatedAt = "created_at8",
    ErrorReason = "error_reason2",
    LastUpdatedAt = "last_updated_at8",
    TransactionType = "transaction_type2",
    Fees = new List<Fee>
    {
        new Fee
        {
            Type = "mdr",
            Amount = FeeAmount.FromPrecision(0),
            Currency = "USD",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Metadata = new Metadata
    {
        HasSubtransactions = false,
        TotalSubtransactions = 0,
        TransactionHierarchyLevel = "parent",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

