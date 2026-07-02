
# Empty Refund Amt Exception

*This model accepts additional fields of type object.*

## Structure

`EmptyRefundAmtException`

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
    if (e is EmptyRefundAmtException)
    {
        // TODO: Handle EmptyRefundAmtException
        Console.WriteLine(e.Message);
    }
}
```

