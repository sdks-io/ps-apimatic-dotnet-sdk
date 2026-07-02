
# Success 36 Exception

*This model accepts additional fields of type object.*

## Structure

`Success36Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Frequency` | `string` | Required | - |
| `Rule` | `string` | Required | - |
| `MValue` | `int` | Required | - |
| `TotalDeductedAmount` | `string` | Required | - |
| `RecurringMandateIds` | `List<string>` | Required | - |
| `Email` | `string` | Required | - |
| `NextMandateDate` | `int` | Required | - |
| `CustomerId` | `string` | Required | - |
| `MandateId` | `string` | Required | - |
| `MandateMaxAmount` | `int` | Required | - |
| `AmountVariability` | `string` | Required | - |
| `StartDate` | `string` | Required | - |
| `EndDate` | `string` | Required | - |
| `PauseStartDate` | `string` | Required | - |
| `PauseEndDate` | `string` | Required | - |
| `SessionId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is Success36Exception)
    {
        // TODO: Handle Success36Exception
        Console.WriteLine(e.Message);
    }
}
```

