# MetadataFunctionApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createMetadataFunction**](MetadataFunctionApi.md#createMetadataFunction) | **POST** /api/metadata/function | Create metadata function |
| [**deleteMetadataFunction**](MetadataFunctionApi.md#deleteMetadataFunction) | **DELETE** /api/metadata/function/{id} | Delete metadata function by ID |
| [**getMetadataFunctionById**](MetadataFunctionApi.md#getMetadataFunctionById) | **GET** /api/metadata/function/{id} | Get metadata function by ID |
| [**listMetadataFunctions**](MetadataFunctionApi.md#listMetadataFunctions) | **GET** /api/metadata/function | Get all metadata functions |
| [**updateMetadataFunction**](MetadataFunctionApi.md#updateMetadataFunction) | **PUT** /api/metadata/function/{id} | Update metadata function by ID |


<a id="createMetadataFunction"></a>
# **createMetadataFunction**
> MetadataFunctionResponse createMetadataFunction(traceId, metadataFunctionRequest)

Create metadata function



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.MetadataFunctionApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    MetadataFunctionApi apiInstance = new MetadataFunctionApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    MetadataFunctionRequest metadataFunctionRequest = new MetadataFunctionRequest(); // MetadataFunctionRequest | 
    try {
      MetadataFunctionResponse result = apiInstance.createMetadataFunction(traceId, metadataFunctionRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MetadataFunctionApi#createMetadataFunction");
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
| **metadataFunctionRequest** | [**MetadataFunctionRequest**](MetadataFunctionRequest.md)|  | [optional] |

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

<a id="deleteMetadataFunction"></a>
# **deleteMetadataFunction**
> deleteMetadataFunction(id, traceId)

Delete metadata function by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.MetadataFunctionApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    MetadataFunctionApi apiInstance = new MetadataFunctionApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      apiInstance.deleteMetadataFunction(id, traceId);
    } catch (ApiException e) {
      System.err.println("Exception when calling MetadataFunctionApi#deleteMetadataFunction");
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

<a id="getMetadataFunctionById"></a>
# **getMetadataFunctionById**
> MetadataFunctionResponse getMetadataFunctionById(id, traceId)

Get metadata function by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.MetadataFunctionApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    MetadataFunctionApi apiInstance = new MetadataFunctionApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      MetadataFunctionResponse result = apiInstance.getMetadataFunctionById(id, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MetadataFunctionApi#getMetadataFunctionById");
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

<a id="listMetadataFunctions"></a>
# **listMetadataFunctions**
> List&lt;MetadataFunctionResponse&gt; listMetadataFunctions(traceId)

Get all metadata functions



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.MetadataFunctionApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    MetadataFunctionApi apiInstance = new MetadataFunctionApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      List<MetadataFunctionResponse> result = apiInstance.listMetadataFunctions(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MetadataFunctionApi#listMetadataFunctions");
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

[**List&lt;MetadataFunctionResponse&gt;**](MetadataFunctionResponse.md)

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

<a id="updateMetadataFunction"></a>
# **updateMetadataFunction**
> MetadataFunctionResponse updateMetadataFunction(id, traceId, metadataFunctionRequest)

Update metadata function by ID



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.MetadataFunctionApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    MetadataFunctionApi apiInstance = new MetadataFunctionApi(defaultClient);
    String id = ""; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    MetadataFunctionRequest metadataFunctionRequest = new MetadataFunctionRequest(); // MetadataFunctionRequest | 
    try {
      MetadataFunctionResponse result = apiInstance.updateMetadataFunction(id, traceId, metadataFunctionRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MetadataFunctionApi#updateMetadataFunction");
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
| **metadataFunctionRequest** | [**MetadataFunctionRequest**](MetadataFunctionRequest.md)|  | [optional] |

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

