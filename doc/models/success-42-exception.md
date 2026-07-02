
# Success 42 Exception

*This model accepts additional fields of type object.*

## Structure

`Success42Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DataProperty` | [`Data`](../../doc/models/data.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is Success42Exception)
    {
        // TODO: Handle Success42Exception
        Console.WriteLine(e.Message);
    }
}
```

