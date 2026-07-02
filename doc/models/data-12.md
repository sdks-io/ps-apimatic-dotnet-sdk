
# Data 12

*This model accepts additional fields of type object.*

## Structure

`Data12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Settlements` | [`List<Settlement>`](../../doc/models/settlement.md) | Required | - |
| `Pagination` | [`Pagination`](../../doc/models/pagination.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Data12 data12 = new Data12
{
    Settlements = new List<Settlement>
    {
        new Settlement
        {
            SettlementId = "1234",
            Amount = 100,
            Currency = "USD",
            Status = "settled",
            SettledOn = -41795,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Settlement
        {
            SettlementId = "5678",
            Amount = 100,
            Currency = "USD",
            Status = "settled",
            SettledOn = -41795,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Pagination = new Pagination
    {
        CurrentPage = 1,
        PageSize = 2,
        TotalElements = 2,
        TotalPages = 1,
        First = true,
        Last = true,
        HasNext = false,
        HasPrevious = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

