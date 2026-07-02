
# Transaction Data

*This model accepts additional fields of type object.*

## Structure

`TransactionData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Flow` | `string` | Required | - |
| `Extra` | `object` | Required | - |
| `Country` | `string` | Required | - |
| `Attempts` | `List<string>` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

TransactionData transactionData = new TransactionData
{
    PaymentMethod = "",
    Flow = "payform",
    Extra = ApiHelper.JsonDeserialize<object>("{}"),
    Country = "",
    Attempts = new List<string>
    {

    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

