
# Refund on Failed or Pending Transactions Exception

*This model accepts additional fields of type object.*

## Structure

`RefundOnFailedOrPendingTransactionsException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageProperty` | `string` | Required | - |
| `Code` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is RefundOnFailedOrPendingTransactionsException)
    {
        // TODO: Handle RefundOnFailedOrPendingTransactionsException
        Console.WriteLine(e.Message);
    }
}
```

