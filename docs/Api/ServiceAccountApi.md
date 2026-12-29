# Gopad\ServiceAccountApi



All URIs are relative to https://try.gopad.eu/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createServiceAccount()**](ServiceAccountApi.md#createServiceAccount) | **POST** /service-accounts | Create a service account |
| [**createServiceAccountToken()**](ServiceAccountApi.md#createServiceAccountToken) | **POST** /service-accounts/{service_account_id}/tokens | Create an access token for a service account |
| [**deleteServiceAccount()**](ServiceAccountApi.md#deleteServiceAccount) | **DELETE** /service-accounts/{service_account_id} | Delete a service account and its tokens |
| [**deleteServiceAccountToken()**](ServiceAccountApi.md#deleteServiceAccountToken) | **DELETE** /service-accounts/{service_account_id}/tokens/{token_id} | Revoke an access token of a service account |
| [**listServiceAccountTokens()**](ServiceAccountApi.md#listServiceAccountTokens) | **GET** /service-accounts/{service_account_id}/tokens | Fetch the access tokens of a service account |
| [**listServiceAccounts()**](ServiceAccountApi.md#listServiceAccounts) | **GET** /service-accounts | Fetch all service accounts |
| [**updateServiceAccount()**](ServiceAccountApi.md#updateServiceAccount) | **PUT** /service-accounts/{service_account_id} | Update a service account |


## `createServiceAccount()`

```php
createServiceAccount($createServiceAccountRequest): \Gopad\Model\ServiceAccount
```

Create a service account

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: Header
$config = Gopad\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Gopad\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure Bearer authorization: Bearer
$config = Gopad\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Gopad\Api\ServiceAccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$createServiceAccountRequest = new \Gopad\Model\CreateServiceAccountRequest(); // \Gopad\Model\CreateServiceAccountRequest | The service account to create

try {
    $result = $apiInstance->createServiceAccount($createServiceAccountRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceAccountApi->createServiceAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createServiceAccountRequest** | [**\Gopad\Model\CreateServiceAccountRequest**](../Model/CreateServiceAccountRequest.md)| The service account to create | |

### Return type

[**\Gopad\Model\ServiceAccount**](../Model/ServiceAccount.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createServiceAccountToken()`

```php
createServiceAccountToken($serviceAccountId, $createProfileTokenRequest): \Gopad\Model\AccessTokenCreated
```

Create an access token for a service account

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: Header
$config = Gopad\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Gopad\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure Bearer authorization: Bearer
$config = Gopad\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Gopad\Api\ServiceAccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$serviceAccountId = 'serviceAccountId_example'; // string | A service account identifier or username
$createProfileTokenRequest = new \Gopad\Model\CreateProfileTokenRequest(); // \Gopad\Model\CreateProfileTokenRequest | The access token to create

try {
    $result = $apiInstance->createServiceAccountToken($serviceAccountId, $createProfileTokenRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceAccountApi->createServiceAccountToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **serviceAccountId** | **string**| A service account identifier or username | |
| **createProfileTokenRequest** | [**\Gopad\Model\CreateProfileTokenRequest**](../Model/CreateProfileTokenRequest.md)| The access token to create | |

### Return type

[**\Gopad\Model\AccessTokenCreated**](../Model/AccessTokenCreated.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteServiceAccount()`

```php
deleteServiceAccount($serviceAccountId): \Gopad\Model\Notification
```

Delete a service account and its tokens

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: Header
$config = Gopad\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Gopad\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure Bearer authorization: Bearer
$config = Gopad\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Gopad\Api\ServiceAccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$serviceAccountId = 'serviceAccountId_example'; // string | A service account identifier or username

try {
    $result = $apiInstance->deleteServiceAccount($serviceAccountId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceAccountApi->deleteServiceAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **serviceAccountId** | **string**| A service account identifier or username | |

### Return type

[**\Gopad\Model\Notification**](../Model/Notification.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteServiceAccountToken()`

```php
deleteServiceAccountToken($serviceAccountId, $tokenId): \Gopad\Model\Notification
```

Revoke an access token of a service account

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: Header
$config = Gopad\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Gopad\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure Bearer authorization: Bearer
$config = Gopad\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Gopad\Api\ServiceAccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$serviceAccountId = 'serviceAccountId_example'; // string | A service account identifier or username
$tokenId = 'tokenId_example'; // string | An access token identifier

try {
    $result = $apiInstance->deleteServiceAccountToken($serviceAccountId, $tokenId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceAccountApi->deleteServiceAccountToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **serviceAccountId** | **string**| A service account identifier or username | |
| **tokenId** | **string**| An access token identifier | |

### Return type

[**\Gopad\Model\Notification**](../Model/Notification.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listServiceAccountTokens()`

```php
listServiceAccountTokens($serviceAccountId): \Gopad\Model\ListProfileTokens200Response
```

Fetch the access tokens of a service account

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: Header
$config = Gopad\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Gopad\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure Bearer authorization: Bearer
$config = Gopad\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Gopad\Api\ServiceAccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$serviceAccountId = 'serviceAccountId_example'; // string | A service account identifier or username

try {
    $result = $apiInstance->listServiceAccountTokens($serviceAccountId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceAccountApi->listServiceAccountTokens: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **serviceAccountId** | **string**| A service account identifier or username | |

### Return type

[**\Gopad\Model\ListProfileTokens200Response**](../Model/ListProfileTokens200Response.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listServiceAccounts()`

```php
listServiceAccounts($search, $sort, $order, $limit, $offset): \Gopad\Model\ListServiceAccounts200Response
```

Fetch all service accounts

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: Header
$config = Gopad\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Gopad\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure Bearer authorization: Bearer
$config = Gopad\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Gopad\Api\ServiceAccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$search = 'search_example'; // string | Search query
$sort = 'sort_example'; // string | Sorting column
$order = 'asc'; // string | Sorting order
$limit = 100; // int | Paging limit
$offset = 0; // int | Paging offset

try {
    $result = $apiInstance->listServiceAccounts($search, $sort, $order, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceAccountApi->listServiceAccounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **search** | **string**| Search query | [optional] |
| **sort** | **string**| Sorting column | [optional] |
| **order** | **string**| Sorting order | [optional] [default to &#39;asc&#39;] |
| **limit** | **int**| Paging limit | [optional] [default to 100] |
| **offset** | **int**| Paging offset | [optional] [default to 0] |

### Return type

[**\Gopad\Model\ListServiceAccounts200Response**](../Model/ListServiceAccounts200Response.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateServiceAccount()`

```php
updateServiceAccount($serviceAccountId, $updateServiceAccountRequest): \Gopad\Model\ServiceAccount
```

Update a service account

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: Header
$config = Gopad\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Gopad\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure Bearer authorization: Bearer
$config = Gopad\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Gopad\Api\ServiceAccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$serviceAccountId = 'serviceAccountId_example'; // string | A service account identifier or username
$updateServiceAccountRequest = new \Gopad\Model\UpdateServiceAccountRequest(); // \Gopad\Model\UpdateServiceAccountRequest | The service account to update

try {
    $result = $apiInstance->updateServiceAccount($serviceAccountId, $updateServiceAccountRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceAccountApi->updateServiceAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **serviceAccountId** | **string**| A service account identifier or username | |
| **updateServiceAccountRequest** | [**\Gopad\Model\UpdateServiceAccountRequest**](../Model/UpdateServiceAccountRequest.md)| The service account to update | |

### Return type

[**\Gopad\Model\ServiceAccount**](../Model/ServiceAccount.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
