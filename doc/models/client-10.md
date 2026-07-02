
# Client 10

*This model accepts additional fields of type object.*

## Structure

`Client10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `Cc` | `List<string>` | Required | - |
| `Bcc` | `List<string>` | Required | - |
| `Gender` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Client10 client10 = new Client10
{
    CustomerId = "NA",
    Email = "ashishm.21190@gmail.com",
    Phone = "+14377717874",
    FullName = "Test test",
    DateOfBirth = "1970-07-10",
    StreetAddress = "10 New Burlington Street Apt. 214",
    Country = "CA",
    City = "London",
    ZipCode = "W1S 3BE",
    Cc = new List<string>
    {

    },
    Bcc = new List<string>
    {

    },
    Gender = "MALE",
    StateCode = "QLD",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

