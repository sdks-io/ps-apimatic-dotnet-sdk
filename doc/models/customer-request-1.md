
# Customer Request 1

*This model accepts additional fields of type object.*

## Structure

`CustomerRequest1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FullName` | `string` | Required | - |
| `EmailId` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `PhoneNo` | `string` | Required | - |
| `City` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `Address` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `CustRegDate` | `string` | Required | - |
| `SuccessTxn` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CustomerRequest1 customerRequest1 = new CustomerRequest1
{
    FullName = "Gouri Shankar3",
    EmailId = "gouri@paysecure.com",
    DateOfBirth = "1990-11-27",
    PhoneNo = "+91 9413666514",
    City = "Dausa",
    StateCode = "Raj",
    ZipCode = "202021",
    Address = "Somnath Nagar",
    Country = "IN",
    CustRegDate = "2023-12-28",
    SuccessTxn = "33",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

