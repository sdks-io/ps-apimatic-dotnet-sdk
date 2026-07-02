
# Payment Methods Error Exception

*This model accepts additional fields of type object.*

## Structure

`PaymentMethodsErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `All` | [`List<All>`](../../doc/models/all.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PaymentMethodsErrorException)
    {
        // TODO: Handle PaymentMethodsErrorException
        Console.WriteLine(e.Message);
    }
}
```

