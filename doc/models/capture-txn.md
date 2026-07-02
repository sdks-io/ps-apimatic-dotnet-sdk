
# Capture Txn

*This model accepts additional fields of type object.*

## Structure

`CaptureTxn`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CaptureId` | `string` | Required | - |
| `PurchaseId` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `FxAmount` | `double` | Required | - |
| `Status` | `string` | Required | - |
| `PspReference` | `string` | Required | - |
| `MerchantReference` | `string` | Required | - |
| `CreatedAt` | `int` | Required | - |
| `UpdatedAt` | `int` | Required | - |
| `WhiteId` | `int` | Required | - |
| `FxCurrency` | `string` | Required | - |
| `BankMid` | `string` | Required | - |
| `IsTest` | `bool` | Required | - |
| `Currency` | `string` | Required | - |
| `AmountInUsd` | `double` | Required | - |
| `MerchantName` | `string` | Required | - |
| `BankName` | `string` | Required | - |
| `BankId` | `string` | Required | - |
| `TrxMethod` | `string` | Required | - |
| `RollingReserve` | `double` | Required | - |
| `TransFees` | `double` | Required | - |
| `Mdr` | `double` | Required | - |
| `IsSettlementPending` | `int` | Required | - |
| `ParentId` | `int` | Required | - |
| `TransSettlementId` | `string` | Required | - |
| `ErrorSettlementId` | `string` | Required | - |
| `MerchantId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CaptureTxn captureTxn = new CaptureTxn
{
    CaptureId = "41e31f9f-1e98-4f4d-b48c-7d1ed488fc3f",
    PurchaseId = "69cd361053d7b783ebf7324d",
    Amount = 10,
    FxAmount = 10,
    Status = "PAID",
    PspReference = "pspReference8",
    MerchantReference = "64534345",
    CreatedAt = 1775056447,
    UpdatedAt = 1775056447,
    WhiteId = 0,
    FxCurrency = "EUR",
    BankMid = "payneticsexternal3ds",
    IsTest = false,
    Currency = "EUR",
    AmountInUsd = 11.85,
    MerchantName = "KailashMerchant",
    BankName = "paynatics-aft_",
    BankId = "532",
    TrxMethod = "CARDS",
    RollingReserve = 0,
    TransFees = 0,
    Mdr = 0,
    IsSettlementPending = 0,
    ParentId = 0,
    TransSettlementId = "transSettlementId6",
    ErrorSettlementId = "errorSettlementId2",
    MerchantId = "589",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

