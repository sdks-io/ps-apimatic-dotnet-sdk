
# Error 1 Exception

*This model accepts additional fields of type object.*

## Structure

`Error1Exception`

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
    if (e is Error1Exception)
    {
        // TODO: Handle Error1Exception
        Console.WriteLine(e.Message);
    }
}
```

