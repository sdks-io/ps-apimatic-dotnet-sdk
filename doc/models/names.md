
# Names

*This model accepts additional fields of type object.*

## Structure

`Names`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Netbanking` | `string` | Required | - |
| `Amex` | `string` | Required | - |
| `Master` | `string` | Required | - |
| `CryptoBridge` | `string` | Required | - |
| `Payid` | `string` | Required | - |
| `Spei` | `string` | Required | - |
| `Discover` | `string` | Required | - |
| `Jcb` | `string` | Required | - |
| `Visa` | `string` | Required | - |
| `Neosurf` | `string` | Required | - |
| `InteracETransfer` | `string` | Required | - |
| `ThirdpartyUpi` | `string` | Required | - |
| `VirtualIban` | `string` | Required | - |
| `Banktransfer` | `string` | Required | - |
| `Diners` | `string` | Required | - |
| `InteracRequestMoney` | `string` | Required | - |
| `UpiCollect` | `string` | Required | - |
| `UpiQr` | `string` | Required | - |
| `Mobilemoney` | `string` | Required | - |
| `FawryPay` | `string` | Required | - |
| `VirtualAccount` | `string` | Required | - |
| `Pix` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Names names = new Names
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
};
```

