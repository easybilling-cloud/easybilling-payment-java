

# UpdateAccountRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** | Name for this customer account |  [optional] |
|**addressLine1** | **String** | Primary address line |  [optional] |
|**addressLine2** | **String** | Secondary address line |  [optional] |
|**country** | **String** | Country code |  [optional] |
|**state** | **String** | State or province |  [optional] |
|**city** | **String** | City name |  [optional] |
|**postalCode** | **String** | Postal or ZIP code |  [optional] |
|**email** | **String** | Email address |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**source** | **String** | Source of the account |  [optional] |
|**taxExempt** | **Boolean** | Tax exempt used for tax engine integration |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| IN_ACTIVE | &quot;in-active&quot; |
| DRAFT | &quot;draft&quot; |



