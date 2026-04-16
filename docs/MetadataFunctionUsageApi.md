# MetadataFunctionUsageApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**addMetadataFunctionUsage**](MetadataFunctionUsageApi.md#addMetadataFunctionUsage) | **POST** /api/metadata/function/usage | Add object to function |
| [**removeMetadataFunctionUsage**](MetadataFunctionUsageApi.md#removeMetadataFunctionUsage) | **DELETE** /api/metadata/function/usage/{id} | Remove object from function |


<a id="addMetadataFunctionUsage"></a>
# **addMetadataFunctionUsage**
> MetadataFunctionResponse addMetadataFunctionUsage(traceId, metadataFunctionUsageRequest)

Add object to function



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.MetadataFunctionUsageApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    MetadataFunctionUsageApi apiInstance = new MetadataFunctionUsageApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    MetadataFunctionUsageRequest metadataFunctionUsageRequest = new MetadataFunctionUsageRequest(); // MetadataFunctionUsageRequest | 
    try {
      MetadataFunctionResponse result = apiInstance.addMetadataFunctionUsage(traceId, metadataFunctionUsageRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MetadataFunctionUsageApi#addMetadataFunctionUsage");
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
| **metadataFunctionUsageRequest** | [**MetadataFunctionUsageRequest**](MetadataFunctionUsageRequest.md)|  | [optional] |

### Return type

[**MetadataFunctionResponse**](MetadataFunctionResponse.md)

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

<a id="removeMetadataFunctionUsage"></a>
# **removeMetadataFunctionUsage**
> MetadataFunctionResponse removeMetadataFunctionUsage(id, traceId)

Remove object from function



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.MetadataFunctionUsageApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    MetadataFunctionUsageApi apiInstance = new MetadataFunctionUsageApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      MetadataFunctionResponse result = apiInstance.removeMetadataFunctionUsage(id, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MetadataFunctionUsageApi#removeMetadataFunctionUsage");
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

[**MetadataFunctionResponse**](MetadataFunctionResponse.md)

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

