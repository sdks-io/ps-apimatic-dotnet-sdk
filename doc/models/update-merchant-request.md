
# Update Merchant Request

*This model accepts additional fields of type object.*

## Structure

`UpdateMerchantRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LegalName` | `string` | Required | - |
| `RegNo` | `string` | Required | - |
| `WebsiteUrl` | `string` | Required | - |
| `IecNo` | `string` | Required | - |
| `TradingStartDate` | `string` | Required | - |
| `DateOfIncorporation` | `string` | Required | - |
| `TradingAddress` | `string` | Required | - |
| `TradingCountry` | `string` | Required | - |
| `TradingState` | `string` | Required | - |
| `TradingPostal` | `string` | Required | - |
| `CorporateAddress` | `string` | Required | - |
| `CorporateCountry` | `string` | Required | - |
| `CorporateState` | `string` | Required | - |
| `CorporatePostal` | `string` | Required | - |
| `BusinessPhone` | `string` | Required | - |
| `ContactPhone` | `string` | Required | - |
| `ContactName` | `string` | Required | - |
| `OfficerTitle` | `string` | Required | - |
| `OfficerName` | `string` | Required | - |
| `DefaultCurrency` | `string` | Required | - |
| `DefaultTimezone` | `string` | Required | - |
| `AllowedPaymentMethods` | `List<string>` | Required | - |
| `AllowedCurrencies` | `List<string>` | Required | - |
| `IsLiveTransactionAllowed` | `bool` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

UpdateMerchantRequest updateMerchantRequest = new UpdateMerchantRequest
{
    LegalName = "Test Prithvirajtest2 Merchants Pvt Ltd",
    RegNo = "CIN123456789",
    WebsiteUrl = "https://testprithvi.com",
    IecNo = "fdsfkshf",
    TradingStartDate = "2022-01-01",
    DateOfIncorporation = "2021-06-15",
    TradingAddress = "123 Trading Street, Mumbai",
    TradingCountry = "IN",
    TradingState = "Maharashtra",
    TradingPostal = "400001",
    CorporateAddress = "456 Corporate Avenue, Mumbai",
    CorporateCountry = "IN",
    CorporateState = "Maharashtra",
    CorporatePostal = "400002",
    BusinessPhone = "+912212345678",
    ContactPhone = "+919876543210",
    ContactName = "Prithvi Kashyap",
    OfficerTitle = "Director",
    OfficerName = "Prithvi Kashyap",
    DefaultCurrency = "EUR",
    DefaultTimezone = "UTC",
    AllowedPaymentMethods = new List<string>
    {
        "PayByBank",
    },
    AllowedCurrencies = new List<string>
    {
        "GBP",
        "AED",
    },
    IsLiveTransactionAllowed = true,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

