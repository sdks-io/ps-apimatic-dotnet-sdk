
# Create Customer Request

*This model accepts additional fields of type object.*

## Structure

`CreateCustomerRequest`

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
| `MerchantCustomerId` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam10`](../../doc/models/extra-param-10.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreateCustomerRequest createCustomerRequest = new CreateCustomerRequest
{
    FullName = "Rahul Agarwal",
    EmailId = "rahul+26@paysecure.net",
    DateOfBirth = "1994-06-03",
    PhoneNo = "+91 797639082",
    City = "Jaipur",
    StateCode = "RJ",
    ZipCode = "302018",
    Address = "House Number 53, Vaishali Nagar, Jaipur",
    Country = "IN",
    MerchantCustomerId = "rahultestcustomer@paysecure.net",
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

