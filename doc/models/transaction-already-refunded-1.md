
# Transaction Already Refunded 1

*This model accepts additional fields of type object.*

## Structure

`TransactionAlreadyRefunded1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Message` | `string` | Required | - |
| `Code` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

TransactionAlreadyRefunded1 transactionAlreadyRefunded1 = new TransactionAlreadyRefunded1
{
    Message = "Transaction cannot be cancelled in status: refunded",
    Code = "transaction_error",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

