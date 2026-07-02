
# Payment Method Success

*This model accepts additional fields of type object.*

## Structure

`PaymentMethodSuccess`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AvailablePaymentMethods` | `List<string>` | Required | - |
| `ByCountry` | [`ByCountry`](../../doc/models/by-country.md) | Required | - |
| `CountryNames` | [`CountryNames`](../../doc/models/country-names.md) | Required | - |
| `Names` | [`Names`](../../doc/models/names.md) | Required | - |
| `CardMethods` | `List<string>` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PaymentMethodSuccess paymentMethodSuccess = new PaymentMethodSuccess
{
    AvailablePaymentMethods = new List<string>
    {
        "MASTER",
        "visa",
        "jcb",
        "amex",
        "CRYPTO-BRIDGE",
        "FawryPay",
        "INTERAC-E-TRANSFER",
        "INTERAC-REQUEST-MONEY",
        "MOBILEMONEY",
        "NEOSURF",
        "PAYID",
        "PIX",
        "SPEI",
        "THIRDPARTY-UPI",
        "discover",
        "BANKTRANSFER",
        "VIRTUAL-IBAN",
        "UPI-COLLECT",
        "UPI-QR",
        "VIRTUAL-ACCOUNT",
        "DINERS",
        "NETBANKING",
    },
    ByCountry = new ByCountry
    {
        Any = new List<string>
        {
            "MASTER",
            "VISA",
            "JCB",
            "AMEX",
            "CRYPTO-BRIDGE",
            "FawryPay",
            "INTERAC-E-TRANSFER",
            "INTERAC-REQUEST-MONEY",
            "MOBILEMONEY",
            "NEOSURF",
            "PAYID",
            "PIX",
            "SPEI",
            "THIRDPARTY-UPI",
            "DISCOVER",
            "BANKTRANSFER",
            "VIRTUAL-IBAN",
            "UPI-COLLECT",
            "UPI-QR",
            "VIRTUAL-ACCOUNT",
            "DINERS",
            "NETBANKING",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CountryNames = new CountryNames
    {
        Any = "Other",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Names = new Names
    {
        Netbanking = "NETBANKING",
        Amex = "AMEX",
        Master = "Mastercard",
        CryptoBridge = "CRYPTO-BRIDGE",
        Payid = "PAYID",
        Spei = "SPEI",
        Discover = "DISCOVER",
        Jcb = "JCB",
        Visa = "Visa",
        Neosurf = "NEOSURF",
        InteracETransfer = "INTERAC-E-TRANSFER",
        ThirdpartyUpi = "THIRDPARTY-UPI",
        VirtualIban = "VIRTUAL-IBAN",
        Banktransfer = "BANKTRANSFER",
        Diners = "DINERS",
        InteracRequestMoney = "INTERAC-REQUEST-MONEY",
        UpiCollect = "UPI-COLLECT",
        UpiQr = "UPI-QR",
        Mobilemoney = "MOBILEMONEY",
        FawryPay = "FawryPay",
        VirtualAccount = "VIRTUAL-ACCOUNT",
        Pix = "PIX",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CardMethods = new List<string>
    {
        "MASTER",
        "VISA",
        "JCB",
        "AMEX",
        "DISCOVER",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

