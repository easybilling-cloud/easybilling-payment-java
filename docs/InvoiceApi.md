# InvoiceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getAllInvices**](InvoiceApi.md#getAllInvices) | **GET** /api/invoices | Get invoices |
| [**getCreditMemo**](InvoiceApi.md#getCreditMemo) | **GET** /api/credit-memos | Get credit memo |
| [**getCreditMemosByMemoId**](InvoiceApi.md#getCreditMemosByMemoId) | **GET** /api/credit-memos/{memoId} | Get credit memo details by id |
| [**getInvoiceDetailByInvoiceId**](InvoiceApi.md#getInvoiceDetailByInvoiceId) | **GET** /api/invoices/{invoiceId} | Get invoice details by id |


<a id="getAllInvices"></a>
# **getAllInvices**
> List&lt;InvoiceInfo&gt; getAllInvices(accountNumber, traceId)

Get invoices



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.InvoiceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    InvoiceApi apiInstance = new InvoiceApi(defaultClient);
    String accountNumber = "ACC-0000000001"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      List<InvoiceInfo> result = apiInstance.getAllInvices(accountNumber, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvoiceApi#getAllInvices");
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

[**List&lt;InvoiceInfo&gt;**](InvoiceInfo.md)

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

<a id="getCreditMemo"></a>
# **getCreditMemo**
> List&lt;CreditMemoListRes&gt; getCreditMemo(accountNumber, traceId)

Get credit memo



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.InvoiceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    InvoiceApi apiInstance = new InvoiceApi(defaultClient);
    String accountNumber = "ACC-0000000001"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      List<CreditMemoListRes> result = apiInstance.getCreditMemo(accountNumber, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvoiceApi#getCreditMemo");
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

[**List&lt;CreditMemoListRes&gt;**](CreditMemoListRes.md)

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

<a id="getCreditMemosByMemoId"></a>
# **getCreditMemosByMemoId**
> CreditMemoRes getCreditMemosByMemoId(memoId, traceId)

Get credit memo details by id



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.InvoiceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    InvoiceApi apiInstance = new InvoiceApi(defaultClient);
    String memoId = "memoId_example"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      CreditMemoRes result = apiInstance.getCreditMemosByMemoId(memoId, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvoiceApi#getCreditMemosByMemoId");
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
| **memoId** | **String**|  | |
| **traceId** | **String**|  | [optional] |

### Return type

[**CreditMemoRes**](CreditMemoRes.md)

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

<a id="getInvoiceDetailByInvoiceId"></a>
# **getInvoiceDetailByInvoiceId**
> InvoiceDetailInfo getInvoiceDetailByInvoiceId(invoiceId, traceId)

Get invoice details by id



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.InvoiceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    InvoiceApi apiInstance = new InvoiceApi(defaultClient);
    String invoiceId = "{{invoice}}"; // String | invoice to be searched
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      InvoiceDetailInfo result = apiInstance.getInvoiceDetailByInvoiceId(invoiceId, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvoiceApi#getInvoiceDetailByInvoiceId");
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
| **invoiceId** | **String**| invoice to be searched | |
| **traceId** | **String**|  | [optional] |

### Return type

[**InvoiceDetailInfo**](InvoiceDetailInfo.md)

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

