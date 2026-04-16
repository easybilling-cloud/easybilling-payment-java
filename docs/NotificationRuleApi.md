# NotificationRuleApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createNotificationRule**](NotificationRuleApi.md#createNotificationRule) | **POST** /api/notification/rule | Create notification rule |
| [**deleteNotificationRule**](NotificationRuleApi.md#deleteNotificationRule) | **DELETE** /api/notification/rule/{id} | Delete notification rule by ID |
| [**getNotificationRuleById**](NotificationRuleApi.md#getNotificationRuleById) | **GET** /api/notification/rule/{id} | Get notification rule by ID |
| [**listNotificationRules**](NotificationRuleApi.md#listNotificationRules) | **GET** /api/notification/rule | Get all notification rules |
| [**updateNotificationRule**](NotificationRuleApi.md#updateNotificationRule) | **PUT** /api/notification/rule/{id} | Update notification rule by ID |


<a id="createNotificationRule"></a>
# **createNotificationRule**
> NotificationRuleResponse createNotificationRule(traceId, notificationRuleRequest)

Create notification rule



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.NotificationRuleApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    NotificationRuleApi apiInstance = new NotificationRuleApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    NotificationRuleRequest notificationRuleRequest = new NotificationRuleRequest(); // NotificationRuleRequest | 
    try {
      NotificationRuleResponse result = apiInstance.createNotificationRule(traceId, notificationRuleRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling NotificationRuleApi#createNotificationRule");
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
| **notificationRuleRequest** | [**NotificationRuleRequest**](NotificationRuleRequest.md)|  | [optional] |

### Return type

[**NotificationRuleResponse**](NotificationRuleResponse.md)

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

<a id="deleteNotificationRule"></a>
# **deleteNotificationRule**
> deleteNotificationRule(id, traceId)

Delete notification rule by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.NotificationRuleApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    NotificationRuleApi apiInstance = new NotificationRuleApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      apiInstance.deleteNotificationRule(id, traceId);
    } catch (ApiException e) {
      System.err.println("Exception when calling NotificationRuleApi#deleteNotificationRule");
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

<a id="getNotificationRuleById"></a>
# **getNotificationRuleById**
> NotificationRuleResponse getNotificationRuleById(id, traceId)

Get notification rule by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.NotificationRuleApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    NotificationRuleApi apiInstance = new NotificationRuleApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      NotificationRuleResponse result = apiInstance.getNotificationRuleById(id, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling NotificationRuleApi#getNotificationRuleById");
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

[**NotificationRuleResponse**](NotificationRuleResponse.md)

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

<a id="listNotificationRules"></a>
# **listNotificationRules**
> List&lt;NotificationRuleResponse&gt; listNotificationRules(traceId)

Get all notification rules



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.NotificationRuleApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    NotificationRuleApi apiInstance = new NotificationRuleApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      List<NotificationRuleResponse> result = apiInstance.listNotificationRules(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling NotificationRuleApi#listNotificationRules");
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

[**List&lt;NotificationRuleResponse&gt;**](NotificationRuleResponse.md)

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

<a id="updateNotificationRule"></a>
# **updateNotificationRule**
> NotificationRuleResponse updateNotificationRule(id, traceId, notificationRuleRequest)

Update notification rule by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.NotificationRuleApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    NotificationRuleApi apiInstance = new NotificationRuleApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    NotificationRuleRequest notificationRuleRequest = new NotificationRuleRequest(); // NotificationRuleRequest | 
    try {
      NotificationRuleResponse result = apiInstance.updateNotificationRule(id, traceId, notificationRuleRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling NotificationRuleApi#updateNotificationRule");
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
| **notificationRuleRequest** | [**NotificationRuleRequest**](NotificationRuleRequest.md)|  | [optional] |

### Return type

[**NotificationRuleResponse**](NotificationRuleResponse.md)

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

