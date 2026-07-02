
# Get Settlement Data

*This model accepts additional fields of type object.*

## Structure

`GetSettlementData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data12`](../../doc/models/data-12.md) | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

GetSettlementData getSettlementData = new GetSettlementData
{
    Status = "success",
    Data = new Data12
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
    },
    ReqId = "123456",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

