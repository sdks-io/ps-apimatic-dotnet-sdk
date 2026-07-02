
# Success 19

*This model accepts additional fields of type object.*

## Structure

`Success19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `MerchantCustomerId` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `EmailId` | `string` | Required | - |
| `DateOfBirth` | `string` | Required | - |
| `PhoneNo` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `City` | `string` | Required | - |
| `ZipCode` | `string` | Required | - |
| `Address` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `CustRegDate` | `string` | Required | - |
| `SuccessTrans` | `int` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `LastUpdated` | `int` | Required | - |
| `LastActivity` | `int` | Required | - |
| `ExtraParam` | [`ExtraParam10`](../../doc/models/extra-param-10.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Success19 success19 = new Success19
{
    CustomerId = "691afbc6fd96d34a8113a34d",
    MerchantCustomerId = "rahultestcustomer@paysecure.net",
    FullName = "Rahul Agarwal",
    EmailId = "rahul+26@paysecure.net",
    DateOfBirth = "1994-06-03",
    PhoneNo = "+91 797639082",
    BrandId = "1d666074-39be-4b90-aec9-e9de78fbdcb9",
    City = "Jaipur",
    ZipCode = "302018",
    Address = "House Number 53, Vaishali Nagar, Jaipur",
    Country = "IN",
    StateCode = "RJ",
    CustRegDate = "2023-12-27",
    SuccessTrans = 0,
    CreatedOn = 1763376070,
    LastUpdated = 0,
    LastActivity = 1763376070,
    ExtraParam = new ExtraParam10
    {
        Param1 = "value1",
        Param2 = "value2",
        Param3 = "value3",
        Param4 = "value4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

