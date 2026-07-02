
# Pay in Details

*This model accepts additional fields of type object.*

## Structure

`PayInDetails`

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

PayInDetails payInDetails = new PayInDetails
{
    Name = "INTERAC",
    EmailAddress = "transfer@ieft.ca",
    SecretQa = "66a8c78af1fc2f768304bce4",
    SecretAnswer = "ps8766a8af",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

