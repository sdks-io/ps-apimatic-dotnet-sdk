
# Failure Exception

*This model accepts additional fields of type object.*

## Structure

`FailureException`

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
    if (e is FailureException)
    {
        // TODO: Handle FailureException
        Console.WriteLine(e.Message);
    }
}
```

