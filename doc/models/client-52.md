
# Client 52

*This model accepts additional fields of type object.*

## Structure

`Client52`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `FullName` | `string` | Required | - |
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

Client52 client52 = new Client52
{
    CustomerId = "NA",
    Email = "himanshu1@paysecure.net",
    FullName = "OpHM",
    DateOfBirth = "1800-01-01",
    StreetAddress = "SB-124",
    Country = "BR",
    City = "DLJPR",
    ZipCode = "110001",
    Cc = new List<string>
    {

    },
    Bcc = new List<string>
    {

    },
    StateCode = "DL",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

