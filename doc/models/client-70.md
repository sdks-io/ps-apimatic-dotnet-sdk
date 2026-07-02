
# Client 70

*This model accepts additional fields of type object.*

## Structure

`Client70`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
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

Client70 client70 = new Client70
{
    CustomerId = "NA",
    Email = "arun44@gmail.com",
    Phone = "+237679544810",
    FullName = "Olive Tsafack",
    StreetAddress = "test test",
    Country = "AU",
    City = "123",
    ZipCode = "234567",
    Cc = new List<string>
    {

    },
    Bcc = new List<string>
    {

    },
    StateCode = "ca",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

