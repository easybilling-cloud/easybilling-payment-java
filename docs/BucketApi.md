# BucketApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getBucketsByAccountId**](BucketApi.md#getBucketsByAccountId) | **GET** /api/buckets | Get buckets by account number |


<a id="getBucketsByAccountId"></a>
# **getBucketsByAccountId**
> List&lt;BucketResponse&gt; getBucketsByAccountId(accountNumber, traceId)

Get buckets by account number



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.BucketApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    BucketApi apiInstance = new BucketApi(defaultClient);
    String accountNumber = "ACC-0000000001"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      List<BucketResponse> result = apiInstance.getBucketsByAccountId(accountNumber, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BucketApi#getBucketsByAccountId");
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
| **accountNumber** | **String**|  | [optional] |
| **traceId** | **String**|  | [optional] |

### Return type

[**List&lt;BucketResponse&gt;**](BucketResponse.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Found the Buckets |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not Found |  -  |
| **500** | Internal Server Error |  -  |

