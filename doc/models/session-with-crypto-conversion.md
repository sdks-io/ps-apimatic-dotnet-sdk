
# Session with Crypto Conversion

*This model accepts additional fields of type object.*

## Structure

`SessionWithCryptoConversion`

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

SessionWithCryptoConversion sessionWithCryptoConversion = new SessionWithCryptoConversion
{
    SessionUrl = "https://api.paysecure.net/payment-session/691b02b48c73dd76eedaa379/",
    BrandId = "brand_id_value",
    CustomerId = "68fed1855ebbe829416b08c6",
    SessionId = "691b02b48c73dd76eedaa379",
    ExpiryOn = 1763378744,
    CreatedOn = 1763377844,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

