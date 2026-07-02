
# Checking Balance Payout Error

*This model accepts additional fields of type object.*

## Structure

`CheckingBalancePayoutError`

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

CheckingBalancePayoutError checkingBalancePayoutError = new CheckingBalancePayoutError
{
    Message = "Error Message",
    Code = "No currency account found",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

