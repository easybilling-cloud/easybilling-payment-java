# WebhookConfigApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createWebhookConfig**](WebhookConfigApi.md#createWebhookConfig) | **POST** /api/webhook/config | Create webhook configuration |
| [**deleteWebhookConfig**](WebhookConfigApi.md#deleteWebhookConfig) | **DELETE** /api/webhook/config/{id} | Delete webhook configuration by ID |
| [**listWebhookConfigs**](WebhookConfigApi.md#listWebhookConfigs) | **GET** /api/webhook/config | Get all webhook configurations |
| [**updateWebhookConfig**](WebhookConfigApi.md#updateWebhookConfig) | **PUT** /api/webhook/config/{id} | Update webhook configuration by ID |


<a id="createWebhookConfig"></a>
# **createWebhookConfig**
> WebhookConfigResponse createWebhookConfig(traceId, webhookConfigRequest)

Create webhook configuration



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookConfigApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookConfigApi apiInstance = new WebhookConfigApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    WebhookConfigRequest webhookConfigRequest = new WebhookConfigRequest(); // WebhookConfigRequest | 
    try {
      WebhookConfigResponse result = apiInstance.createWebhookConfig(traceId, webhookConfigRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookConfigApi#createWebhookConfig");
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
| **webhookConfigRequest** | [**WebhookConfigRequest**](WebhookConfigRequest.md)|  | [optional] |

### Return type

[**WebhookConfigResponse**](WebhookConfigResponse.md)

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

<a id="deleteWebhookConfig"></a>
# **deleteWebhookConfig**
> deleteWebhookConfig(id, traceId)

Delete webhook configuration by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookConfigApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookConfigApi apiInstance = new WebhookConfigApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      apiInstance.deleteWebhookConfig(id, traceId);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookConfigApi#deleteWebhookConfig");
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

<a id="listWebhookConfigs"></a>
# **listWebhookConfigs**
> List&lt;WebhookConfigResponse&gt; listWebhookConfigs(traceId)

Get all webhook configurations



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookConfigApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookConfigApi apiInstance = new WebhookConfigApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      List<WebhookConfigResponse> result = apiInstance.listWebhookConfigs(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookConfigApi#listWebhookConfigs");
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

[**List&lt;WebhookConfigResponse&gt;**](WebhookConfigResponse.md)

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

<a id="updateWebhookConfig"></a>
# **updateWebhookConfig**
> WebhookConfigResponse updateWebhookConfig(id, traceId, webhookConfigRequest)

Update webhook configuration by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.WebhookConfigApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    WebhookConfigApi apiInstance = new WebhookConfigApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    WebhookConfigRequest webhookConfigRequest = new WebhookConfigRequest(); // WebhookConfigRequest | 
    try {
      WebhookConfigResponse result = apiInstance.updateWebhookConfig(id, traceId, webhookConfigRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookConfigApi#updateWebhookConfig");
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
| **webhookConfigRequest** | [**WebhookConfigRequest**](WebhookConfigRequest.md)|  | [optional] |

### Return type

[**WebhookConfigResponse**](WebhookConfigResponse.md)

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

