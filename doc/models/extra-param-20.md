
# Extra Param 20

*This model accepts additional fields of type object.*

## Structure

`ExtraParam20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Param1` | `string` | Required | - |
| `ShowCryptoConversion` | `string` | Required | - |
| `CryptoCurrencies` | `string` | Required | - |
| `Param3` | `string` | Required | - |
| `Param4` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam20 extraParam20 = new ExtraParam20
{
    Param1 = "value1",
    ShowCryptoConversion = "yes",
    CryptoCurrencies = "[\"BTC\",\"ETH\",\"USDT\",\"XRP\",\"LTC\",\"DOGE\",\"ETC\",\"BNB\",\"USDC\",\"SOL\",\"ADA\",\"BCH\",\"DASH\",\"BTG\",\"ZEC\",\"DGB\",\"EOS\",\"XLM\",\"TRX\",\"QTUM\",\"POL\",\"SHIB\",\"LINK\",\"DAI\",\"TON\",\"AVAX\",\"FDUSD\",\"ARB\",\"OP\"]",
    Param3 = "value3",
    Param4 = "value4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

