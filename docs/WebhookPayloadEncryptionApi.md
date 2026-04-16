# WebhookPayloadEncryptionApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**decryptPayload**](WebhookPayloadEncryptionApi.md#decryptPayload) | **POST** /api/webhook/payload/decrypt | Decrypt payload |
| [**encryptPayload**](WebhookPayloadEncryptionApi.md#encryptPayload) | **POST** /api/webhook/payload/encrypt | Encrypt payload |


<a id="decryptPayload"></a>
# **decryptPayload**
> DecryptPayload200Response decryptPayload(traceId, encryptedPayloadResponse)

Decrypt payload

Decrypt an encrypted payload

### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookPayloadEncryptionApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookPayloadEncryptionApi apiInstance = new WebhookPayloadEncryptionApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    EncryptedPayloadResponse encryptedPayloadResponse = new EncryptedPayloadResponse(); // EncryptedPayloadResponse | 
    try {
      DecryptPayload200Response result = apiInstance.decryptPayload(traceId, encryptedPayloadResponse);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookPayloadEncryptionApi#decryptPayload");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **traceId** | **String**|  | [optional] |
| **encryptedPayloadResponse** | [**EncryptedPayloadResponse**](EncryptedPayloadResponse.md)|  | [optional] |

### Return type

[**DecryptPayload200Response**](DecryptPayload200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not Found |  -  |
| **500** | Internal Server Error |  -  |

<a id="encryptPayload"></a>
# **encryptPayload**
> EncryptedPayloadResponse encryptPayload(body, traceId)

Encrypt payload

Encrypt a raw JSON payload using the active encryption key

### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookPayloadEncryptionApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookPayloadEncryptionApi apiInstance = new WebhookPayloadEncryptionApi(defaultClient);
    String body = "body_example"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      EncryptedPayloadResponse result = apiInstance.encryptPayload(body, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookPayloadEncryptionApi#encryptPayload");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **body** | **String**|  | |
| **traceId** | **String**|  | [optional] |

### Return type

[**EncryptedPayloadResponse**](EncryptedPayloadResponse.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not Found |  -  |
| **500** | Internal Server Error |  -  |

