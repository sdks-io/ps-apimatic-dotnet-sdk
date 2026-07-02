
# Optional Input

*This model accepts additional fields of type object.*

## Structure

`OptionalInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LastBets` | `string` | Required | - |
| `LastWins` | `string` | Required | - |
| `TotalBonuses` | `string` | Required | - |
| `LastRealBets` | `string` | Required | - |
| `LastRealWins` | `string` | Required | - |
| `TotalDeposits` | `string` | Required | - |
| `LastBonusBets` | `string` | Required | - |
| `LastBonusWins` | `string` | Required | - |
| `AverageRealBet` | `string` | Required | - |
| `LastBetsAmount` | `string` | Required | - |
| `LastWinsAmount` | `string` | Required | - |
| `AverageBonusBet` | `string` | Required | - |
| `BonusToDeposits` | `string` | Required | - |
| `LastDepositDate` | `string` | Required | - |
| `TotalWithdrawals` | `string` | Required | - |
| `IsPhoneConfirmed` | `string` | Required | - |
| `MoneyInMoneyOut` | `string` | Required | - |
| `LastDepositAmount` | `string` | Required | - |
| `LastFreespinsDate` | `string` | Required | - |
| `LastFreespinsName` | `string` | Required | - |
| `LastFreeBonusDate` | `string` | Required | - |
| `LastFreeBonusName` | `string` | Required | - |
| `TotalBonusesAmount` | `string` | Required | - |
| `LastFreespinsAmount` | `string` | Required | - |
| `LastFreespinsStatus` | `string` | Required | - |
| `LastRealBetsAmount` | `string` | Required | - |
| `LastRealWinsAmount` | `string` | Required | - |
| `TotalDepositsAmount` | `string` | Required | - |
| `LastBonusBetsAmount` | `string` | Required | - |
| `LastBonusWinsAmount` | `string` | Required | - |
| `LastFreeBonusAmount` | `string` | Required | - |
| `LastFreeBonusStatus` | `string` | Required | - |
| `LastDepositBonusDate` | `string` | Required | - |
| `LastDepositBonusName` | `string` | Required | - |
| `LastFreespinsCurrency` | `string` | Required | - |
| `LastFreespinsWagering` | `string` | Required | - |
| `WithdrawalsToDeposits` | `string` | Required | - |
| `LastFreeBonusCurrency` | `string` | Required | - |
| `LastFreeBonusWagering` | `string` | Required | - |
| `TotalWithdrawalsAmount` | `string` | Required | - |
| `WithdrawalEwalletEmail` | `string` | Required | - |
| `LastDepositBonusAmount` | `string` | Required | - |
| `LastDepositBonusStatus` | `string` | Required | - |
| `LastDepositBonusCurrency` | `string` | Required | - |
| `LastDepositBonusWagering` | `string` | Required | - |
| `Session` | `string` | Required | - |
| `PaymentMode` | `string` | Required | - |
| `CardFullname` | `string` | Required | - |
| `CardBin` | `string` | Required | - |
| `CardHash` | `string` | Required | - |
| `CardLast` | `string` | Required | - |
| `CardExpire` | `string` | Required | - |
| `AvsResult` | `string` | Required | - |
| `CvvResult` | `string` | Required | - |
| `ScaMethod` | `string` | Required | - |
| `UserBankAccount` | `string` | Required | - |
| `UserBankName` | `string` | Required | - |
| `UserBalance` | `string` | Required | - |
| `UserVerificationLevel` | `string` | Required | - |
| `Status3D` | `string` | Required | - |
| `Regulation` | `string` | Required | - |
| `PaymentProvider` | `string` | Required | - |
| `PhoneNumber` | `string` | Required | - |
| `TransactionType` | `string` | Required | - |
| `TransactionAmount` | `string` | Required | - |
| `TransactionCurrency` | `string` | Required | - |
| `MerchantId` | `string` | Required | - |
| `DetailsUrl` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `PersonType` | `string` | Required | - |
| `Gender` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

OptionalInput optionalInput = new OptionalInput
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
};
```

