# NotificationEventApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**sendNotificationEvent**](NotificationEventApi.md#sendNotificationEvent) | **POST** /api/notification/event | Send notification event |


<a id="sendNotificationEvent"></a>
# **sendNotificationEvent**
> sendNotificationEvent(traceId, notificationEventRequest)

Send notification event

Trigger a notification event for rule analysis

### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.NotificationEventApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    NotificationEventApi apiInstance = new NotificationEventApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    NotificationEventRequest notificationEventRequest = new NotificationEventRequest(); // NotificationEventRequest | 
    try {
      apiInstance.sendNotificationEvent(traceId, notificationEventRequest);
    } catch (ApiException e) {
      System.err.println("Exception when calling NotificationEventApi#sendNotificationEvent");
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
| **notificationEventRequest** | [**NotificationEventRequest**](NotificationEventRequest.md)|  | [optional] |

### Return type

null (empty response body)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Accepted |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **500** | Internal Server Error |  -  |

