

# InvoiceDetailInfo


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountId** | **String** |  |  [optional] |
|**id** | **String** |  |  [optional] |
|**number** | **String** |  |  [optional] |
|**date** | **LocalDate** |  |  [optional] |
|**dueDate** | **LocalDate** |  |  [optional] |
|**totalAmount** | **BigDecimal** |  |  [optional] |
|**subTotal** | **BigDecimal** |  |  [optional] |
|**taxAmount** | **BigDecimal** |  |  [optional] |
|**discountAmount** | **BigDecimal** |  |  [optional] |
|**amountAfterDiscount** | **BigDecimal** |  |  [optional] |
|**currency** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |
|**updatedAt** | **OffsetDateTime** |  |  [optional] |
|**createdBy** | **String** |  |  [optional] |
|**updatedBy** | **String** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**invoiceItems** | [**List&lt;InvoiceItemInfo&gt;**](InvoiceItemInfo.md) |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| DRAFT | &quot;draft&quot; |
| POSTED | &quot;posted&quot; |
| PAID | &quot;paid&quot; |
| REVERSED | &quot;reversed&quot; |



