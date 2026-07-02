
# Client 37

*This model accepts additional fields of type object.*

## Structure

`Client37`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `DocumentId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client37 client37 = new Client37
{
    Email = "test@gmail.com",
    Country = "EG",
    Phone = "9586445444",
    FullName = "Test Person-uk",
    DocumentId = "29206260104051",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

