
# By Country

*This model accepts additional fields of type object.*

## Structure

`ByCountry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Any` | `List<string>` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

ByCountry byCountry = new ByCountry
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
};
```

