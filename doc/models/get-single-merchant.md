
# Get Single Merchant

*This model accepts additional fields of type object.*

## Structure

`GetSingleMerchant`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `Data` | [`Data9`](../../doc/models/data-9.md) | Required | - |
| `Message` | `string` | Required | - |
| `ReqId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

GetSingleMerchant getSingleMerchant = new GetSingleMerchant
{
    Status = "success",
    Data = new Data9
    {
        MerchantId = 4230,
        Email = "test17@paysecure.co",
        Name = "testprithvimerchant17",
        LegalName = "Test Prithvirajtest2 Merchants Pvt Ltd",
        RegNo = "CIN123456789",
        WebsiteUrl = "https://testprithvi.com",
        Category = "3451",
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
        AllowGlobalCollection = true,
        IsLiveTransactionAllowed = true,
        AllowedPaymentMethods = new List<string>
        {
            "PayByBank",
        },
        AllowedCurrencies = new List<string>
        {
            "AED",
            "GBP",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Message = "Merchant details fetched successfully",
    ReqId = "123456",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

