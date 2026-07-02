
# Client 100

*This model accepts additional fields of type object.*

## Structure

`Client100`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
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

Client100 client100 = new Client100
{
    CustomerId = "NA",
    Email = "paysecuretest@gmail.com",
    StreetAddress = "Flat 61 Priory Court Romford RM7 0FY",
    Country = "GB",
    City = "London",
    ZipCode = "234567",
    Cc = new List<string>
    {

    },
    Bcc = new List<string>
    {

    },
    StateCode = "LO",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

