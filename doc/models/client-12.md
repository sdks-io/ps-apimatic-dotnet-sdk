
# Client 12

*This model accepts additional fields of type object.*

## Structure

`Client12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `StreetAddress` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `City` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `DocumentId` | `string` | Required | - |
| `DocumentType` | `string` | Required | - |
| `SpeiClabe` | `string` | Required | - |
| `SpeiDebitCard` | `string` | Required | - |
| `SpeiMobileNo` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client12 client12 = new Client12
{
    Type = "PClientDetails",
    CustomerId = "NA",
    Email = "gouridausa+2@gmail.com",
    Phone = "+14378817874",
    FullName = "Ashish Mistry",
    DateOfBirth = "date_of_birth2",
    StreetAddress = "test test",
    Country = "CA",
    City = "Torronto",
    ZipCode = "234567",
    DocumentId = "documentId4",
    DocumentType = "documentType6",
    SpeiClabe = "spei_clabe8",
    SpeiDebitCard = "spei_debitCard0",
    SpeiMobileNo = "spei_mobileNo6",
    StateCode = "CT",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

