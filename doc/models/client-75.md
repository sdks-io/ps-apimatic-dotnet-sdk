
# Client 75

*This model accepts additional fields of type object.*

## Structure

`Client75`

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
| `TaxNumber` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Client75 client75 = new Client75
{
    CustomerId = "NA",
    Email = "gaurav@gmail.com",
    Phone = "9999999999",
    FullName = "Test test",
    DateOfBirth = "1800-01-01",
    StreetAddress = "test test",
    Country = "US",
    City = "123",
    ZipCode = "234567",
    Cc = new List<string>
    {

    },
    Bcc = new List<string>
    {

    },
    TaxNumber = "39933551809",
    StateCode = "NYC",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

