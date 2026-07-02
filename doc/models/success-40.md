
# Success 40

*This model accepts additional fields of type object.*

## Structure

`Success40`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Mandates` | [`List<Mandate4>`](../../doc/models/mandate-4.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success40 success40 = new Success40
{
    Mandates = new List<Mandate4>
    {
        new Mandate4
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
        },
        new Mandate4
        {
            Status = "CREATED",
            Frequency = "WEEKLY",
            Rule = "on",
            MValue = 6,
            TotalDeductedAmount = "0",
            Email = "test@gmail.com",
            CustomerId = "696bd627b0c24568ade4675e",
            MandateId = "696bd627b0c24568ade4675e",
            MandateMaxAmount = 120,
            AmountVariability = "Variable",
            StartDate = "1768674855",
            RecurringMandateIds = new List<string>
            {
                "recurringMandateIds0",
                "recurringMandateIds1",
            },
            NextMandateDate = 128,
            SessionId = "",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Mandate4
        {
            Status = "ACTIVE",
            Frequency = "WEEKLY",
            Rule = "after",
            MValue = 4,
            TotalDeductedAmount = "0",
            Email = "test@gmail.com",
            CustomerId = "696bd627b0c24568ade4675e",
            MandateId = "69788a5dd1ed27eeb5fb89d6",
            MandateMaxAmount = 120,
            AmountVariability = "Variable",
            StartDate = "1769507493",
            RecurringMandateIds = new List<string>
            {
                "recurringMandateIds0",
                "recurringMandateIds1",
            },
            NextMandateDate = 128,
            SessionId = "",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Mandate4
        {
            Status = "ACTIVE",
            Frequency = "WEEKLY",
            Rule = "after",
            MValue = 4,
            TotalDeductedAmount = "1000",
            Email = "test@gmail.com",
            CustomerId = "696bd627b0c24568ade4675e",
            MandateId = "69788d2f0ea4df4fd4e6eb5b",
            MandateMaxAmount = 120,
            AmountVariability = "Variable",
            StartDate = "1769508214",
            RecurringMandateIds = new List<string>
            {
                "6973ad04fa54ee2cf14f438c",
                "697ce750e6446c7babfe4727",
            },
            NextMandateDate = 128,
            SessionId = "",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Mandate4
        {
            Status = "FAILED",
            Frequency = "WEEKLY",
            Rule = "after",
            MValue = 4,
            TotalDeductedAmount = "0",
            Email = "test@gmail.com",
            CustomerId = "696bd627b0c24568ade4675e",
            MandateId = "697b533b34d180d90cfb2f5f",
            MandateMaxAmount = 120,
            AmountVariability = "Variable",
            StartDate = "1769689915",
            RecurringMandateIds = new List<string>
            {
                "recurringMandateIds0",
                "recurringMandateIds1",
            },
            NextMandateDate = 128,
            SessionId = "",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Mandate4
        {
            Status = "CREATED",
            Frequency = "WEEKLY",
            Rule = "after",
            MValue = 4,
            TotalDeductedAmount = "0",
            Email = "test@gmail.com",
            CustomerId = "696bd627b0c24568ade4675e",
            MandateId = "697de0e15d2e562bf8b4552a",
            MandateMaxAmount = 120,
            AmountVariability = "Variable",
            StartDate = "1769857249",
            RecurringMandateIds = new List<string>
            {
                "recurringMandateIds0",
                "recurringMandateIds1",
            },
            NextMandateDate = 128,
            SessionId = "",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

