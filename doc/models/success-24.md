
# Success 24

*This model accepts additional fields of type object.*

## Structure

`Success24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `Data` | [`List<Datum>`](../../doc/models/datum.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success24 success24 = new Success24
{
    PaymentMethod = "BANKTRANSFER",
    Status = "success",
    Data = new List<Datum>
    {
        new Datum
        {
            Currency = "AUD",
            Balance = "0.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Datum
        {
            Currency = "USD",
            Balance = "46813.79",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Datum
        {
            Currency = "JPY",
            Balance = "1012.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

