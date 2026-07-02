
# Check Transaction Allowed Request

*This model accepts additional fields of type object.*

## Structure

`CheckTransactionAllowedRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Requiredinput` | [`Requiredinput`](../../doc/models/requiredinput.md) | Required | - |
| `OptionalInput` | [`OptionalInput`](../../doc/models/optional-input.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CheckTransactionAllowedRequest checkTransactionAllowedRequest = new CheckTransactionAllowedRequest
{
    Requiredinput = new Requiredinput
    {
        Ip = "111.11.11.11",
        Email = "test@gmail.com",
        Url = "https://www.asos.com/",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OptionalInput = new OptionalInput
    {
        LastBets = "last_bets2",
        LastWins = "",
        TotalBonuses = "",
        LastRealBets = "",
        LastRealWins = "",
        TotalDeposits = "",
        LastBonusBets = "",
        LastBonusWins = "",
        AverageRealBet = "",
        LastBetsAmount = "",
        LastWinsAmount = "",
        AverageBonusBet = "",
        BonusToDeposits = "",
        LastDepositDate = "",
        TotalWithdrawals = "",
        IsPhoneConfirmed = "",
        MoneyInMoneyOut = "",
        LastDepositAmount = "",
        LastFreespinsDate = "",
        LastFreespinsName = "",
        LastFreeBonusDate = "",
        LastFreeBonusName = "",
        TotalBonusesAmount = "",
        LastFreespinsAmount = "",
        LastFreespinsStatus = "",
        LastRealBetsAmount = "",
        LastRealWinsAmount = "",
        TotalDepositsAmount = "",
        LastBonusBetsAmount = "",
        LastBonusWinsAmount = "",
        LastFreeBonusAmount = "",
        LastFreeBonusStatus = "",
        LastDepositBonusDate = "",
        LastDepositBonusName = "",
        LastFreespinsCurrency = "",
        LastFreespinsWagering = "",
        WithdrawalsToDeposits = "",
        LastFreeBonusCurrency = "",
        LastFreeBonusWagering = "",
        TotalWithdrawalsAmount = "",
        WithdrawalEwalletEmail = "",
        LastDepositBonusAmount = "",
        LastDepositBonusStatus = "",
        LastDepositBonusCurrency = "",
        LastDepositBonusWagering = "",
        Session = "",
        PaymentMode = "",
        CardFullname = "",
        CardBin = "",
        CardHash = "",
        CardLast = "",
        CardExpire = "",
        AvsResult = "",
        CvvResult = "",
        ScaMethod = "",
        UserBankAccount = "",
        UserBankName = "",
        UserBalance = "",
        UserVerificationLevel = "",
        Status3D = "",
        Regulation = "",
        PaymentProvider = "",
        PhoneNumber = "",
        TransactionType = "",
        TransactionAmount = "",
        TransactionCurrency = "",
        MerchantId = "",
        DetailsUrl = "",
        Name = "",
        PersonType = "",
        Gender = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

