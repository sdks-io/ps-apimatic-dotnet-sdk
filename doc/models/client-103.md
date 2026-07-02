
# Client 103

*This model accepts additional fields of type object.*

## Structure

`Client103`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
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

Client103 client103 = new Client103
{
    CustomerId = "NA",
    Email = "recurring@yopmail.com",
    DateOfBirth = "1800-01-01",
    StreetAddress = "120, jaipur",
    Country = "CA",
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

