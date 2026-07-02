
# Whitelist Upload Failure Exception

*This model accepts additional fields of type object.*

## Structure

`WhitelistUploadFailureException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageProperty` | `string` | Required | - |
| `Code` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is WhitelistUploadFailureException)
    {
        // TODO: Handle WhitelistUploadFailureException
        Console.WriteLine(e.Message);
    }
}
```

