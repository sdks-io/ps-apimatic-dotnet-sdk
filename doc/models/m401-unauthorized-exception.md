
# M401 Unauthorized Exception

*This model accepts additional fields of type object.*

## Structure

`M401UnauthorizedException`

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
    if (e is M401UnauthorizedException)
    {
        // TODO: Handle M401UnauthorizedException
        Console.WriteLine(e.Message);
    }
}
```

