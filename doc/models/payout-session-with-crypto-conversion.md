
# Payout Session with Crypto Conversion

*This model accepts additional fields of type object.*

## Structure

`PayoutSessionWithCryptoConversion`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SessionUrl` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `CustomerId` | `string` | Required | - |
| `SessionId` | `string` | Required | - |
| `ExpiryOn` | `int` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayoutSessionWithCryptoConversion payoutSessionWithCryptoConversion = new PayoutSessionWithCryptoConversion
{
    SessionUrl = "https://staging.paysecure.net/payoutSession/68341e385f895955355d5671/",
    BrandId = "{yourBrandID}",
    CustomerId = "67c9983fba18400ab6cceb8f",
    SessionId = "68341e385f895955355d5671",
    ExpiryOn = 1748246972,
    CreatedOn = 1748246072,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

