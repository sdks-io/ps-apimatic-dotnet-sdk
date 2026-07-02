
# Success 44 Exception

*This model accepts additional fields of type object.*

## Structure

`Success44Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DataProperty` | [`Data2`](../../doc/models/data-2.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is Success44Exception)
    {
        // TODO: Handle Success44Exception
        Console.WriteLine(e.Message);
    }
}
```

