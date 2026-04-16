

# EncryptionKeyResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  [optional] |
|**publicKey** | **String** |  |  [optional] |
|**privateKey** | **String** |  |  [optional] |
|**keyVersion** | **Integer** |  |  [optional] |
|**keyStatus** | [**KeyStatusEnum**](#KeyStatusEnum) | Key status. Possible values: active, expired, revoked |  [optional] |
|**expiredAt** | **OffsetDateTime** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |



## Enum: KeyStatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| EXPIRED | &quot;expired&quot; |
| REVOKED | &quot;revoked&quot; |



