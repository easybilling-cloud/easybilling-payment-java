

# BucketResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Unique identifier |  [optional] |
|**accountId** | **String** | Account identifier |  [optional] |
|**contractId** | **String** | Contract identifier |  [optional] |
|**contractSegmentId** | **String** | Contract segment identifier |  [optional] |
|**externalReferenceId** | **String** | External reference identifier |  [optional] |
|**totalBalance** | **Double** | Total balance |  [optional] |
|**remainingBalance** | **Double** | Remaining balance |  [optional] |
|**uom** | **String** | Unit of measure for resource-based-credit; currency for currency-based-credit |  [optional] |
|**cost** | **Double** | the cost of the bucket credits  |  [optional] |
|**validFrom** | **LocalDate** | Valid from date |  [optional] |
|**validTo** | **LocalDate** | Valid to date |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) | Type |  [optional] |
|**sourceId** | **String** |  |  [optional] |
|**status** | **String** |  |  [optional] |
|**sourceItemId** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |
|**createdBy** | **String** |  |  [optional] |
|**updatedAt** | **OffsetDateTime** |  |  [optional] |
|**updatedBy** | **String** |  |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| RESOUCE_BASED_CREDIT | &quot;resouce-based-credit&quot; |
| CURRENCY_BASED_CREDIT | &quot;currency-based-credit&quot; |



