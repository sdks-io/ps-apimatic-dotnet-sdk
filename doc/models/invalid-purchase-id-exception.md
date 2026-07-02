
# Invalid Purchase Id Exception

*This model accepts additional fields of type object.*

## Structure

`InvalidPurchaseIdException`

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
    if (e is InvalidPurchaseIdException)
    {
        // TODO: Handle InvalidPurchaseIdException
        Console.WriteLine(e.Message);
    }
}
```

