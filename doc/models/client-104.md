
# Client 104

*This model accepts additional fields of type object.*

## Structure

`Client104`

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
| `BankAccountNumber` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Client104 client104 = new Client104
{
    CustomerId = "NA",
    Email = "sl68792.bravo@bravapay.com",
    Phone = "0557719399",
    FullName = "Test user",
    DateOfBirth = "2004-07-12",
    StreetAddress = "10 New Burlington StreetApt. 214",
    Country = "CA",
    City = "London",
    ZipCode = "W1S 3BE",
    Cc = new List<string>
    {

    },
    Bcc = new List<string>
    {

    },
    TaxNumber = "+447755564318",
    BankAccountNumber = "1345789678",
    StateCode = "QLD",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

