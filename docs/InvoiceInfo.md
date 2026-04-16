

# InvoiceInfo


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountId** | **String** |  |  [optional] |
|**id** | **String** |  |  [optional] |
|**number** | **String** |  |  [optional] |
|**date** | **LocalDate** |  |  [optional] |
|**dueDate** | **LocalDate** |  |  [optional] |
|**totalAmount** | **BigDecimal** |  |  [optional] |
|**balance** | **BigDecimal** |  |  [optional] |
|**taxAmount** | **BigDecimal** |  |  [optional] |
|**subTotal** | **BigDecimal** |  |  [optional] |
|**trialAdjustedAmount** | **BigDecimal** |  |  [optional] |
|**discountAmount** | **BigDecimal** |  |  [optional] |
|**surchargeAmount** | **BigDecimal** |  |  [optional] |
|**currency** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |
|**updatedAt** | **OffsetDateTime** |  |  [optional] |
|**createdBy** | **String** |  |  [optional] |
|**updatedBy** | **String** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| DRAFT | &quot;draft&quot; |
| POSTED | &quot;posted&quot; |
| PAID | &quot;paid&quot; |
| CANCELLED | &quot;cancelled&quot; |



