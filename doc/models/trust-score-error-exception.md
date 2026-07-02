
# Trust Score Error Exception

*This model accepts additional fields of type object.*

## Structure

`TrustScoreErrorException`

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
    if (e is TrustScoreErrorException)
    {
        // TODO: Handle TrustScoreErrorException
        Console.WriteLine(e.Message);
    }
}
```

