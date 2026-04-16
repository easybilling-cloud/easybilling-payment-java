

# ContractActionItemRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | [**TypeEnum**](#TypeEnum) | Contract action type |  [optional] |
|**createContractWithPlan** | [**List&lt;CreateContractWithPlanAction&gt;**](CreateContractWithPlanAction.md) | Create a recurring subscripton contract with a plan |  [optional] |
|**createContractWithPlanItem** | [**List&lt;CreateContractWithPlanItemAction&gt;**](CreateContractWithPlanItemAction.md) | Create prepaid credits |  [optional] |
|**switchPlan** | [**SwitchPlanAction**](SwitchPlanAction.md) |  |  [optional] |
|**earlyRenew** | [**EarlyRenewAction**](EarlyRenewAction.md) |  |  [optional] |
|**renew** | [**RenewAction**](RenewAction.md) |  |  [optional] |
|**updatePrice** | [**List&lt;UpdatePriceAction&gt;**](UpdatePriceAction.md) | Update prices for a contract |  [optional] |
|**cancel** | [**CancelAction**](CancelAction.md) |  |  [optional] |
|**externalReferenceId** | **String** | External reference identifier, e.g., an external Order ID. |  [optional] |
|**immediatelyPay** | **Boolean** | Indicates whether payment should be made immediately (true for immediate payment). |  [optional] |
|**paymentInfo** | [**PaymentInfo**](PaymentInfo.md) |  |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| CREATE_CONTRACT_WITH_PLAN | &quot;create-contract-with-plan&quot; |
| CREATE_CONTRACT_WITH_PLAN_ITEM | &quot;create-contract-with-plan-item&quot; |
| SWITCH_PLAN | &quot;switch-plan&quot; |
| EARLY_RENEW | &quot;early-renew&quot; |
| UPDATE_PRICE | &quot;update-price&quot; |
| CANCEL | &quot;cancel&quot; |
| RENEW | &quot;renew&quot; |



