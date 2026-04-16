

# CreditMemoRes


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**number** | **String** |  |  |
|**accountId** | **String** |  |  |
|**subTotal** | **Integer** |  |  |
|**discountAmount** | **Integer** |  |  |
|**amountAfterDiscount** | **Integer** |  |  |
|**taxAmount** | **Integer** |  |  |
|**totalAmount** | **Integer** |  |  |
|**currency** | **String** |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**date** | **String** |  |  |
|**dueDate** | **String** |  |  |
|**originalInvoiceId** | **String** |  |  |
|**invoiceTaxTransactionId** | **String** |  |  |
|**externalReferenceId** | **String** |  |  |
|**reasonCode** | **String** |  |  |
|**taxTransactionId** | **String** |  |  |
|**items** | [**List&lt;CreditMemoResItemsInner&gt;**](CreditMemoResItemsInner.md) |  |  |
|**createdAt** | **String** |  |  |
|**updatedAt** | **String** |  |  |
|**createdBy** | **String** |  |  |
|**updatedBy** | **String** |  |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| DRAFT | &quot;draft&quot; |
| POSTED | &quot;posted&quot; |
| REFUNDED | &quot;refunded&quot; |



