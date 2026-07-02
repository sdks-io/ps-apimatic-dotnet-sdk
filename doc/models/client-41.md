
# Client 41

*This model accepts additional fields of type object.*

## Structure

`Client41`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `Cc` | `List<string>` | Required | - |
| `Bcc` | `List<string>` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Client41 client41 = new Client41
{
    Email = "deepakdeepaksinghal@gmail.com",
    DateOfBirth = "1970-07-10",
    StreetAddress = "10 New Burlington Street Apt. 214",
    Country = "IN",
    City = "London",
    ZipCode = "W1S 3BE",
    Cc = new List<string>
    {

    },
    Bcc = new List<string>
    {

    },
    StateCode = "QLD",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

