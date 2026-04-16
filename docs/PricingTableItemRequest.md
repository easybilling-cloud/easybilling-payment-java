

# PricingTableItemRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**tier** | **Integer** |  |  |
|**start** | **Long** |  |  [optional] |
|**end** | **Long** |  |  [optional] |
|**price** | **BigDecimal** |  |  |
|**ceilingPrice** | **BigDecimal** |  |  [optional] |
|**floorPrice** | **BigDecimal** |  |  [optional] |
|**blockSize** | **Long** |  |  [optional] |
|**priceFormat** | [**PriceFormatEnum**](#PriceFormatEnum) |  |  |
|**currency** | **String** |  |  [optional] |



## Enum: PriceFormatEnum

| Name | Value |
|---- | -----|
| PER_UNIT | &quot;per-unit&quot; |
| FLAT_FEE | &quot;flat-fee&quot; |
| PER_BLOCK | &quot;per-block&quot; |



