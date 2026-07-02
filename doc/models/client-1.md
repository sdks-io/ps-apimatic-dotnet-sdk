
# Client 1

*This model accepts additional fields of type object.*

## Structure

`Client1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Phone` | `string` | Required | - |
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

Client1 client1 = new Client1
{
    CustomerId = "NA",
    Email = "rahultest@gmail.com",
    Phone = "6393000899",
    StreetAddress = "test test",
    Country = "IN",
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

