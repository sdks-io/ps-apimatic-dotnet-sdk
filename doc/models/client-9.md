
# Client 9

*This model accepts additional fields of type object.*

## Structure

`Client9`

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
| `AvatarUrl` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Client9 client9 = new Client9
{
    CustomerId = "NA",
    Email = "ashishm.21190@gmail.com",
    Phone = "+447755564318",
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
    AvatarUrl = "https://res.cloudinary.com/w22/image/upload/v1663783641/photos/currencies/ngn.png",
    StateCode = "QLD",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

