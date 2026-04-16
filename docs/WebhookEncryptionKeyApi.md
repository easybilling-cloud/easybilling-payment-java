# WebhookEncryptionKeyApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**generateEncryptionKey**](WebhookEncryptionKeyApi.md#generateEncryptionKey) | **POST** /api/webhook/key/generate | Generate encryption key |
| [**getActiveEncryptionKey**](WebhookEncryptionKeyApi.md#getActiveEncryptionKey) | **GET** /api/webhook/key/active | Get active encryption key |
| [**listEncryptionKeys**](WebhookEncryptionKeyApi.md#listEncryptionKeys) | **GET** /api/webhook/key | List all encryption keys |
| [**revokeEncryptionKey**](WebhookEncryptionKeyApi.md#revokeEncryptionKey) | **DELETE** /api/webhook/key/{id} | Revoke encryption key by ID |
| [**rotateEncryptionKey**](WebhookEncryptionKeyApi.md#rotateEncryptionKey) | **POST** /api/webhook/key/rotate | Rotate encryption key |


<a id="generateEncryptionKey"></a>
# **generateEncryptionKey**
> EncryptionKeyResponse generateEncryptionKey(traceId)

Generate encryption key



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookEncryptionKeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookEncryptionKeyApi apiInstance = new WebhookEncryptionKeyApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      EncryptionKeyResponse result = apiInstance.generateEncryptionKey(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookEncryptionKeyApi#generateEncryptionKey");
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

### Return type

[**EncryptionKeyResponse**](EncryptionKeyResponse.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not Found |  -  |
| **500** | Internal Server Error |  -  |

<a id="getActiveEncryptionKey"></a>
# **getActiveEncryptionKey**
> EncryptionKeyResponse getActiveEncryptionKey(traceId)

Get active encryption key



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookEncryptionKeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookEncryptionKeyApi apiInstance = new WebhookEncryptionKeyApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      EncryptionKeyResponse result = apiInstance.getActiveEncryptionKey(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookEncryptionKeyApi#getActiveEncryptionKey");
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

### Return type

[**EncryptionKeyResponse**](EncryptionKeyResponse.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not Found |  -  |
| **500** | Internal Server Error |  -  |

<a id="listEncryptionKeys"></a>
# **listEncryptionKeys**
> List&lt;EncryptionKeyResponse&gt; listEncryptionKeys(traceId)

List all encryption keys



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookEncryptionKeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookEncryptionKeyApi apiInstance = new WebhookEncryptionKeyApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      List<EncryptionKeyResponse> result = apiInstance.listEncryptionKeys(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookEncryptionKeyApi#listEncryptionKeys");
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

### Return type

[**List&lt;EncryptionKeyResponse&gt;**](EncryptionKeyResponse.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not Found |  -  |
| **500** | Internal Server Error |  -  |

<a id="revokeEncryptionKey"></a>
# **revokeEncryptionKey**
> revokeEncryptionKey(id, traceId)

Revoke encryption key by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookEncryptionKeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookEncryptionKeyApi apiInstance = new WebhookEncryptionKeyApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      apiInstance.revokeEncryptionKey(id, traceId);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookEncryptionKeyApi#revokeEncryptionKey");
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
| **id** | **String**|  | |
| **traceId** | **String**|  | [optional] |

### Return type

null (empty response body)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not Found |  -  |
| **500** | Internal Server Error |  -  |

<a id="rotateEncryptionKey"></a>
# **rotateEncryptionKey**
> EncryptionKeyResponse rotateEncryptionKey(traceId)

Rotate encryption key



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookEncryptionKeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookEncryptionKeyApi apiInstance = new WebhookEncryptionKeyApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      EncryptionKeyResponse result = apiInstance.rotateEncryptionKey(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookEncryptionKeyApi#rotateEncryptionKey");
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

### Return type

[**EncryptionKeyResponse**](EncryptionKeyResponse.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not Found |  -  |
| **500** | Internal Server Error |  -  |

