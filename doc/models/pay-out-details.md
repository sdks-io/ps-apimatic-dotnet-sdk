
# Pay Out Details

*This model accepts additional fields of type object.*

## Structure

`PayOutDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `EmailAddress` | `string` | Required | - |
| `SecretQa` | `string` | Required | - |
| `SecretAnswer` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayOutDetails payOutDetails = new PayOutDetails
{
    Name = "INTERAC E-TRANSFER",
    EmailAddress = "ashishm.21190@gmail.com",
    SecretQa = "q66276336575481202",
    SecretAnswer = "a66276336575481202",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

