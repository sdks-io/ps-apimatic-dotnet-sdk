
# Extra Param 21

*This model accepts additional fields of type object.*

## Structure

`ExtraParam21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ShowCryptoConversion` | `string` | Required | - |
| `CryptoCurrencies` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam21 extraParam21 = new ExtraParam21
{
    ShowCryptoConversion = "yes",
    CryptoCurrencies = "[\"BTC\",\"ETH\",\"USDT\",\"XRP\",\"LTC\",\"DOGE\",\"ETC\",\"BNB\",\"USDC\",\"SOL\",\"ADA\",\"BCH\",\"DASH\",\"BTG\",\"ZEC\",\"DGB\",\"EOS\",\"XLM\",\"TRX\",\"QTUM\",\"POL\",\"SHIB\",\"LINK\",\"DAI\",\"TON\",\"AVAX\",\"FDUSD\",\"ARB\",\"OP\"]",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

