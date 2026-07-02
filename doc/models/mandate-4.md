
# Mandate 4

*This model accepts additional fields of type object.*

## Structure

`Mandate4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Frequency` | `string` | Required | - |
| `Rule` | `string` | Required | - |
| `MValue` | `int` | Required | - |
| `TotalDeductedAmount` | `string` | Required | - |
| `RecurringMandateIds` | `List<string>` | Optional | - |
| `Email` | `string` | Required | - |
| `NextMandateDate` | `int?` | Optional | - |
| `CustomerId` | `string` | Required | - |
| `MandateId` | `string` | Required | - |
| `MandateMaxAmount` | `int` | Required | - |
| `AmountVariability` | `string` | Required | - |
| `StartDate` | `string` | Required | - |
| `SessionId` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Mandate4 mandate4 = new Mandate4
{
    Status = "ACTIVE",
    Frequency = "WEEKLY",
    Rule = "after",
    MValue = 4,
    TotalDeductedAmount = "10.00",
    Email = "test@gmail.com",
    CustomerId = "696bd627b0c24568ade4675e",
    MandateId = "696bc39a7bc779fac5201357",
    MandateMaxAmount = 120,
    AmountVariability = "Variable",
    StartDate = "1768670106",
    RecurringMandateIds = new List<string>
    {
        "6973ad04fa54ee2cf14f438c",
        "697ce750e6446c7babfe4727",
    },
    NextMandateDate = 1770398106,
    SessionId = "session_id4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

