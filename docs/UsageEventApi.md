# UsageEventApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**costPreviewDecision**](UsageEventApi.md#costPreviewDecision) | **POST** /api/v1/cost-optimization/decision | Cost preview |
| [**ingestUsageEvents**](UsageEventApi.md#ingestUsageEvents) | **POST** /api/usage-events | Ingest usage events |
| [**ingestUsageEventsPreview**](UsageEventApi.md#ingestUsageEventsPreview) | **POST** /api/usage-events/preview | Ingest usage events preview |


<a id="costPreviewDecision"></a>
# **costPreviewDecision**
> UsageEventIngestionResponse costPreviewDecision(traceId, usageEvent)

Cost preview

support atomic operation: all or nothing max number of usage events: 50 per request

### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.UsageEventApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: integrationToken
    HttpBearerAuth integrationToken = (HttpBearerAuth) defaultClient.getAuthentication("integrationToken");
    integrationToken.setBearerToken("BEARER TOKEN");

    UsageEventApi apiInstance = new UsageEventApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    List<UsageEvent> usageEvent = Arrays.asList(); // List<UsageEvent> | 
    try {
      UsageEventIngestionResponse result = apiInstance.costPreviewDecision(traceId, usageEvent);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling UsageEventApi#costPreviewDecision");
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
| **usageEvent** | [**List&lt;UsageEvent&gt;**](UsageEvent.md)|  | [optional] |

### Return type

[**UsageEventIngestionResponse**](UsageEventIngestionResponse.md)

### Authorization

[integrationToken](../README.md#integrationToken)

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

<a id="ingestUsageEvents"></a>
# **ingestUsageEvents**
> UsageEventIngestionResponse ingestUsageEvents(traceId, usageEvent)

Ingest usage events

support atomic operation: all or nothing max number of usage events: 50 per request

### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.UsageEventApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    UsageEventApi apiInstance = new UsageEventApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    List<UsageEvent> usageEvent = Arrays.asList(); // List<UsageEvent> | 
    try {
      UsageEventIngestionResponse result = apiInstance.ingestUsageEvents(traceId, usageEvent);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling UsageEventApi#ingestUsageEvents");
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
| **usageEvent** | [**List&lt;UsageEvent&gt;**](UsageEvent.md)|  | [optional] |

### Return type

[**UsageEventIngestionResponse**](UsageEventIngestionResponse.md)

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

<a id="ingestUsageEventsPreview"></a>
# **ingestUsageEventsPreview**
> UsageEventIngestionResponse ingestUsageEventsPreview(traceId, usageEvent)

Ingest usage events preview

support atomic operation: all or nothing max number of usage events: 50 per request

### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.UsageEventApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    UsageEventApi apiInstance = new UsageEventApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    List<UsageEvent> usageEvent = Arrays.asList(); // List<UsageEvent> | 
    try {
      UsageEventIngestionResponse result = apiInstance.ingestUsageEventsPreview(traceId, usageEvent);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling UsageEventApi#ingestUsageEventsPreview");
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
| **usageEvent** | [**List&lt;UsageEvent&gt;**](UsageEvent.md)|  | [optional] |

### Return type

[**UsageEventIngestionResponse**](UsageEventIngestionResponse.md)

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

