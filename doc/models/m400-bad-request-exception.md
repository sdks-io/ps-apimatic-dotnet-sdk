
# M400 Bad Request Exception

*This model accepts additional fields of type object.*

## Structure

`M400BadRequestException`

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
    if (e is M400BadRequestException)
    {
        // TODO: Handle M400BadRequestException
        Console.WriteLine(e.Message);
    }
}
```

