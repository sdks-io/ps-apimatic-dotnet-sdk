
# Pay Out Details 1

*This model accepts additional fields of type object.*

## Structure

`PayOutDetails1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EmailAddress` | `string` | Required | - |
| `SecretQa` | `string` | Required | - |
| `SecretAnswer` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayOutDetails1 payOutDetails1 = new PayOutDetails1
{
    EmailAddress = "ashishm.21190@gmail.com",
    SecretQa = "q670200747066759362",
    SecretAnswer = "a670200747066759362",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

