# DefaultApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**apiApiClientsKeyGet**](DefaultApi.md#apiApiClientsKeyGet) | **GET** /api/api-clients/key | get all api key by entity |
| [**apiApiClientsKeyIdDelete**](DefaultApi.md#apiApiClientsKeyIdDelete) | **DELETE** /api/api-clients/key/id | delete api key by id |
| [**apiApiClientsKeyIdGet**](DefaultApi.md#apiApiClientsKeyIdGet) | **GET** /api/api-clients/key/id | get api key info by id |
| [**apiAuthenticateAccountAuthPost**](DefaultApi.md#apiAuthenticateAccountAuthPost) | **POST** /api/authenticate/account-auth | generate customer portal account token |
| [**apiContactMailPost**](DefaultApi.md#apiContactMailPost) | **POST** /api/contact-mail | Contact Mail |
| [**apiContractActionsPost**](DefaultApi.md#apiContractActionsPost) | **POST** /api/contract-actions | Create Contract Action |
| [**apiDataQueryAccountPost**](DefaultApi.md#apiDataQueryAccountPost) | **POST** /api/data-query/account | get a list of payments  def login account |
| [**apiDataQueryPost**](DefaultApi.md#apiDataQueryPost) | **POST** /api/data-query | Get payment list |
| [**apiInvoicesInvoceiIdPaymentsPost**](DefaultApi.md#apiInvoicesInvoceiIdPaymentsPost) | **POST** /api/invoices/{invoceiId}/payments | Payment based on Invoice |
| [**apiPaymentMethodsPost**](DefaultApi.md#apiPaymentMethodsPost) | **POST** /api/payment-methods | Set-up payment method |
| [**apiRefundPost**](DefaultApi.md#apiRefundPost) | **POST** /api/refund | Initiate refund |
| [**apiRefundRefundRequestIdStatusPost**](DefaultApi.md#apiRefundRefundRequestIdStatusPost) | **POST** /api/refund/{refundRequestId}/status | Refresh refund status |
| [**apiTransactionsPost**](DefaultApi.md#apiTransactionsPost) | **POST** /api/transactions | Initiate transaction |
| [**apiTransactionsTransactionIdStatusPost**](DefaultApi.md#apiTransactionsTransactionIdStatusPost) | **POST** /api/transactions/{transactionId}/status | Refresh Transaction Status |
| [**apiTransactionsTransactionIdStatusPut**](DefaultApi.md#apiTransactionsTransactionIdStatusPut) | **PUT** /api/transactions/{transactionId}/status | Close transaction |


<a id="apiApiClientsKeyGet"></a>
# **apiApiClientsKeyGet**
> List&lt;ApiApiClientsKeyGet200ResponseInner&gt; apiApiClientsKeyGet(traceId)

get all api key by entity



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      List<ApiApiClientsKeyGet200ResponseInner> result = apiInstance.apiApiClientsKeyGet(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiApiClientsKeyGet");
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
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

[**List&lt;ApiApiClientsKeyGet200ResponseInner&gt;**](ApiApiClientsKeyGet200ResponseInner.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiApiClientsKeyIdDelete"></a>
# **apiApiClientsKeyIdDelete**
> apiApiClientsKeyIdDelete(id, traceId)

delete api key by id



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String id = "id_example"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      apiInstance.apiApiClientsKeyIdDelete(id, traceId);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiApiClientsKeyIdDelete");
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
| **id** | **String**|  | [optional] |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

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
| **204** |  |  -  |

<a id="apiApiClientsKeyIdGet"></a>
# **apiApiClientsKeyIdGet**
> Object apiApiClientsKeyIdGet(traceId)

get api key info by id



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      Object result = apiInstance.apiApiClientsKeyIdGet(traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiApiClientsKeyIdGet");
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
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

**Object**

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiAuthenticateAccountAuthPost"></a>
# **apiAuthenticateAccountAuthPost**
> Object apiAuthenticateAccountAuthPost(authorization, apiAuthenticateAccountAuthPostRequest, traceId)

generate customer portal account token



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String authorization = ""; // String | The token obtained after the tenant logs in
    ApiAuthenticateAccountAuthPostRequest apiAuthenticateAccountAuthPostRequest = new ApiAuthenticateAccountAuthPostRequest(); // ApiAuthenticateAccountAuthPostRequest | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      Object result = apiInstance.apiAuthenticateAccountAuthPost(authorization, apiAuthenticateAccountAuthPostRequest, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiAuthenticateAccountAuthPost");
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
| **authorization** | **String**| The token obtained after the tenant logs in | |
| **apiAuthenticateAccountAuthPostRequest** | [**ApiAuthenticateAccountAuthPostRequest**](ApiAuthenticateAccountAuthPostRequest.md)|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

**Object**

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiContactMailPost"></a>
# **apiContactMailPost**
> Object apiContactMailPost(contactReq, traceId)

Contact Mail

don&#39;t need auth

### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    ContactReq contactReq = new ContactReq(); // ContactReq | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      Object result = apiInstance.apiContactMailPost(contactReq, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiContactMailPost");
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
| **contactReq** | [**ContactReq**](ContactReq.md)|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

**Object**

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiContractActionsPost"></a>
# **apiContractActionsPost**
> ContractActionResponse apiContractActionsPost(traceId, apiContractActionsPostRequest)

Create Contract Action



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String traceId = "{{$string.uuid}}"; // String | 
    ApiContractActionsPostRequest apiContractActionsPostRequest = new ApiContractActionsPostRequest(); // ApiContractActionsPostRequest | 
    try {
      ContractActionResponse result = apiInstance.apiContractActionsPost(traceId, apiContractActionsPostRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiContractActionsPost");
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
| **apiContractActionsPostRequest** | [**ApiContractActionsPostRequest**](ApiContractActionsPostRequest.md)|  | [optional] |

### Return type

[**ContractActionResponse**](ContractActionResponse.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiDataQueryAccountPost"></a>
# **apiDataQueryAccountPost**
> ApiDataQueryAccountPost200Response apiDataQueryAccountPost(apiDataQueryAccountPostRequest, traceId)

get a list of payments  def login account



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    ApiDataQueryAccountPostRequest apiDataQueryAccountPostRequest = new ApiDataQueryAccountPostRequest(); // ApiDataQueryAccountPostRequest | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      ApiDataQueryAccountPost200Response result = apiInstance.apiDataQueryAccountPost(apiDataQueryAccountPostRequest, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiDataQueryAccountPost");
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
| **apiDataQueryAccountPostRequest** | [**ApiDataQueryAccountPostRequest**](ApiDataQueryAccountPostRequest.md)|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

[**ApiDataQueryAccountPost200Response**](ApiDataQueryAccountPost200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiDataQueryPost"></a>
# **apiDataQueryPost**
> ApiDataQueryAccountPost200Response apiDataQueryPost(apiDataQueryAccountPostRequest, traceId)

Get payment list



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    ApiDataQueryAccountPostRequest apiDataQueryAccountPostRequest = new ApiDataQueryAccountPostRequest(); // ApiDataQueryAccountPostRequest | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      ApiDataQueryAccountPost200Response result = apiInstance.apiDataQueryPost(apiDataQueryAccountPostRequest, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiDataQueryPost");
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
| **apiDataQueryAccountPostRequest** | [**ApiDataQueryAccountPostRequest**](ApiDataQueryAccountPostRequest.md)|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

[**ApiDataQueryAccountPost200Response**](ApiDataQueryAccountPost200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiInvoicesInvoceiIdPaymentsPost"></a>
# **apiInvoicesInvoceiIdPaymentsPost**
> CollectPaymentRes apiInvoicesInvoceiIdPaymentsPost(invoceiId, collectPaymentReq, traceId)

Payment based on Invoice



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String invoceiId = "{{invoice}}"; // String | 
    CollectPaymentReq collectPaymentReq = new CollectPaymentReq(); // CollectPaymentReq | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      CollectPaymentRes result = apiInstance.apiInvoicesInvoceiIdPaymentsPost(invoceiId, collectPaymentReq, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiInvoicesInvoceiIdPaymentsPost");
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
| **invoceiId** | **String**|  | |
| **collectPaymentReq** | [**CollectPaymentReq**](CollectPaymentReq.md)|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

[**CollectPaymentRes**](CollectPaymentRes.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiPaymentMethodsPost"></a>
# **apiPaymentMethodsPost**
> apiPaymentMethodsPost(body, traceId)

Set-up payment method



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    Object body = {"customerIdentifier":"string","paymentGatewayType":"string","redirectUrl":"string","cancelUrl":"string"}; // Object | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      apiInstance.apiPaymentMethodsPost(body, traceId);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiPaymentMethodsPost");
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
| **body** | **Object**|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **400** |  |  -  |

<a id="apiRefundPost"></a>
# **apiRefundPost**
> ApiRefundPost200Response apiRefundPost(apiRefundPostRequest, traceId)

Initiate refund



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    ApiRefundPostRequest apiRefundPostRequest = new ApiRefundPostRequest(); // ApiRefundPostRequest | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      ApiRefundPost200Response result = apiInstance.apiRefundPost(apiRefundPostRequest, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiRefundPost");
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
| **apiRefundPostRequest** | [**ApiRefundPostRequest**](ApiRefundPostRequest.md)|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

[**ApiRefundPost200Response**](ApiRefundPost200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiRefundRefundRequestIdStatusPost"></a>
# **apiRefundRefundRequestIdStatusPost**
> ApiRefundRefundRequestIdStatusPost200Response apiRefundRefundRequestIdStatusPost(refundRequestId, traceId)

Refresh refund status



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String refundRequestId = "refundRequestId_example"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      ApiRefundRefundRequestIdStatusPost200Response result = apiInstance.apiRefundRefundRequestIdStatusPost(refundRequestId, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiRefundRefundRequestIdStatusPost");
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
| **refundRequestId** | **String**|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

[**ApiRefundRefundRequestIdStatusPost200Response**](ApiRefundRefundRequestIdStatusPost200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiTransactionsPost"></a>
# **apiTransactionsPost**
> ApiTransactionsPost200Response apiTransactionsPost(apiTransactionsPostRequest, authorization, traceId)

Initiate transaction



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    ApiTransactionsPostRequest apiTransactionsPostRequest = new ApiTransactionsPostRequest(); // ApiTransactionsPostRequest | 
    String authorization = "Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoiZGVtbyIsImV4cCI6MTc2OTY4MTY2NCwiaWF0IjoxNzY5Njc4MDY0LCJzY29wZSI6IlJPTEVfQURNSU4ifQ.itZ7Eu4HEJ0kpyK31zx5JTG7zfYEXOLv-kDcdd9hUcjYrRgeb_l4JKjmHSm35_Bsn_tKjrNV-ua5e9XP1YwM4Ta5WSECOw6B_ycz434rM7rCCJfG2uKFI6jzLSMSd1XDLm0MQA0Y3yTBYOSLgJXHnpBCbnVxtDCPepkVjFbGKbZLh3-dih8Wg4IJ4wiZbq-G-ulsQD6zXLac0L7N1i7Q3N3gbTiOkBvUNE6UbFP51_VXEU0bXigycHw2hqfkIc7NPVcxPVSpJYs136v0C4DRowu2k3V5g4xvGxxuHagM1k4S1tWvnmsSFbRvPUsppnB6L1ibgwtwd5A5A0z0kb7dOQ"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      ApiTransactionsPost200Response result = apiInstance.apiTransactionsPost(apiTransactionsPostRequest, authorization, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiTransactionsPost");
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
| **apiTransactionsPostRequest** | [**ApiTransactionsPostRequest**](ApiTransactionsPostRequest.md)|  | |
| **authorization** | **String**|  | [optional] |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

[**ApiTransactionsPost200Response**](ApiTransactionsPost200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiTransactionsTransactionIdStatusPost"></a>
# **apiTransactionsTransactionIdStatusPost**
> Object apiTransactionsTransactionIdStatusPost(transactionId, traceId)

Refresh Transaction Status



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String transactionId = "100051"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      Object result = apiInstance.apiTransactionsTransactionIdStatusPost(transactionId, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiTransactionsTransactionIdStatusPost");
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
| **transactionId** | **String**|  | |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

**Object**

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

<a id="apiTransactionsTransactionIdStatusPut"></a>
# **apiTransactionsTransactionIdStatusPut**
> Object apiTransactionsTransactionIdStatusPut(transactionId, targetStatus, traceId)

Close transaction



### Example
```java
// Import classes:
import cloud.eb.payment.sdk.ApiClient;
import cloud.eb.payment.sdk.ApiException;
import cloud.eb.payment.sdk.Configuration;
import cloud.eb.payment.sdk.auth.*;
import cloud.eb.payment.sdk.models.*;
import cloud.eb.payment.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: token
    HttpBearerAuth token = (HttpBearerAuth) defaultClient.getAuthentication("token");
    token.setBearerToken("BEARER TOKEN");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    String transactionId = "100053"; // String | 
    String targetStatus = "closed"; // String | 
    String traceId = "{{$string.uuid}}"; // String | 
    try {
      Object result = apiInstance.apiTransactionsTransactionIdStatusPut(transactionId, targetStatus, traceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#apiTransactionsTransactionIdStatusPut");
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
| **transactionId** | **String**|  | |
| **targetStatus** | **String**|  | [optional] |
| **traceId** | **String**|  | [optional] [default to {{$string.uuid}}] |

### Return type

**Object**

### Authorization

[token](../README.md#token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

