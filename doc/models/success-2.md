
# Success 2

*This model accepts additional fields of type object.*

## Structure

`Success2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client6`](../../doc/models/client-6.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `Purchase` | [`Purchase2`](../../doc/models/purchase-2.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails1`](../../doc/models/issuer-details-1.md) | Required | - |
| `TransactionData` | [`TransactionData`](../../doc/models/transaction-data.md) | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `IsTest` | `bool` | Required | - |
| `BrandId` | `string` | Required | - |
| `SendReceipt` | `bool` | Required | - |
| `IsRecurringToken` | `bool` | Required | - |
| `SkipCapture` | `bool` | Required | - |
| `ReferenceGenerated` | `string` | Required | - |
| `Issued` | `string` | Required | - |
| `Due` | `int` | Required | - |
| `RefundUpto` | `int` | Required | - |
| `CcDescriptor` | `string` | Required | - |
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `int` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `CancelRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `Platform` | `string` | Required | - |
| `CreatedFromIp` | `string` | Required | - |
| `CheckoutUrl` | `string` | Required | - |
| `DirectPostUrl` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success2 success2 = new Success2
{
    PurchaseId = "64bff4fff63e36669499e9c8",
    Client = new Client6
    {
        Email = "example@paysecure.net",
        Phone = "",
        FullName = "",
        DateOfBirth = "",
        PersonalCode = "",
        StreetAddress = "test test",
        Country = "IN",
        City = "123",
        ZipCode = "234567",
        ShippingStreetAddress = "",
        ShippingCountry = "",
        ShippingCity = "",
        ShippingZipCode = "",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        LegalName = "",
        BrandName = "",
        RegistrationNumber = "",
        TaxNumber = "",
        StateCode = "ca",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1690301735,
    Type = "purchase",
    ForceRecurring = false,
    CreatedOn = 1690301698,
    Purchase = new Purchase2
    {
        Currency = "USD",
        Products = new List<Product2>
        {
            new Product2
            {
                Name = "dk",
                Quantity = 1,
                Price = 9,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 9,
        Language = "en",
        Notes = "",
        Debt = 0,
        TotalFormatted = 1,
        RequestClientDetails = new List<string>
        {

        },
        Timezone = "America/Edmonton",
        EmailMessage = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IssuerDetails = new IssuerDetails1
    {
        Website = "",
        LegalStreetAddress = "",
        LegalCountry = "",
        LegalCity = "",
        LegalZipCode = "",
        BankAccounts = new List<BankAccount>
        {
            new BankAccount
            {
                BankAccountProp = "",
                BankCode = "",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        LegalName = "shoes",
        BrandName = "shoes",
        RegistrationNumber = "",
        TaxNumber = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TransactionData = new TransactionData
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = ApiHelper.JsonDeserialize<object>("{}"),
        Country = "",
        Attempts = new List<string>
        {

        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "CANCELLED",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1690301698,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1690301723,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "cancelled",
            Timestamp = 1690301735,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "bd69e8a5-adcf-40de-9e43-2b87cb129a5e",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS194",
    Issued = "2023-07-25",
    Due = 1690301698,
    RefundUpto = 0,
    CcDescriptor = "",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://google.com",
    FailureRedirect = "https://yahoo.com",
    CancelRedirect = "",
    SuccessCallback = "",
    Platform = "API",
    CreatedFromIp = "149.86.53.48",
    CheckoutUrl = "http://18.214.100.20/payments/64bff4fff63e36669499e9c8/",
    DirectPostUrl = "http://18.214.100.20/api/v1/p/64bff4fff63e36669499e9c8/",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

