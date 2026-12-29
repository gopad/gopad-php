# Gopad\WorkspaceApi



All URIs are relative to https://try.gopad.eu/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createWorkspace()**](WorkspaceApi.md#createWorkspace) | **POST** /workspaces | Create a new workspace |
| [**createWorkspaceDocument()**](WorkspaceApi.md#createWorkspaceDocument) | **POST** /workspaces/{workspace_id}/documents | Create a new document in a workspace |
| [**deleteWorkspace()**](WorkspaceApi.md#deleteWorkspace) | **DELETE** /workspaces/{workspace_id} | Delete a specific workspace |
| [**deleteWorkspaceDocument()**](WorkspaceApi.md#deleteWorkspaceDocument) | **DELETE** /workspaces/{workspace_id}/documents/{document_id} | Delete a specific document of a workspace |
| [**listWorkspaceDocuments()**](WorkspaceApi.md#listWorkspaceDocuments) | **GET** /workspaces/{workspace_id}/documents | Fetch all documents of a workspace |
| [**listWorkspaces()**](WorkspaceApi.md#listWorkspaces) | **GET** /workspaces | Fetch all available workspaces |
| [**showWorkspace()**](WorkspaceApi.md#showWorkspace) | **GET** /workspaces/{workspace_id} | Fetch a specific workspace |
| [**showWorkspaceDocument()**](WorkspaceApi.md#showWorkspaceDocument) | **GET** /workspaces/{workspace_id}/documents/{document_id} | Fetch a specific document of a workspace |
| [**updateWorkspace()**](WorkspaceApi.md#updateWorkspace) | **PUT** /workspaces/{workspace_id} | Update a specific workspace |
| [**updateWorkspaceDocument()**](WorkspaceApi.md#updateWorkspaceDocument) | **PUT** /workspaces/{workspace_id}/documents/{document_id} | Update a specific document of a workspace |


## `createWorkspace()`

```php
createWorkspace($createGroupRequest): \Gopad\Model\Workspace
```

Create a new workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$createGroupRequest = new \Gopad\Model\CreateGroupRequest(); // \Gopad\Model\CreateGroupRequest | The workspace data to create

try {
    $result = $apiInstance->createWorkspace($createGroupRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->createWorkspace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createGroupRequest** | [**\Gopad\Model\CreateGroupRequest**](../Model/CreateGroupRequest.md)| The workspace data to create | |

### Return type

[**\Gopad\Model\Workspace**](../Model/Workspace.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createWorkspaceDocument()`

```php
createWorkspaceDocument($workspaceId, $createWorkspaceDocumentRequest): \Gopad\Model\Document
```

Create a new document in a workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspaceId = 'workspaceId_example'; // string | A workspace identifier or slug
$createWorkspaceDocumentRequest = new \Gopad\Model\CreateWorkspaceDocumentRequest(); // \Gopad\Model\CreateWorkspaceDocumentRequest | The document data to create

try {
    $result = $apiInstance->createWorkspaceDocument($workspaceId, $createWorkspaceDocumentRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->createWorkspaceDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspaceId** | **string**| A workspace identifier or slug | |
| **createWorkspaceDocumentRequest** | [**\Gopad\Model\CreateWorkspaceDocumentRequest**](../Model/CreateWorkspaceDocumentRequest.md)| The document data to create | |

### Return type

[**\Gopad\Model\Document**](../Model/Document.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteWorkspace()`

```php
deleteWorkspace($workspaceId): \Gopad\Model\Notification
```

Delete a specific workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspaceId = 'workspaceId_example'; // string | A workspace identifier or slug

try {
    $result = $apiInstance->deleteWorkspace($workspaceId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->deleteWorkspace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspaceId** | **string**| A workspace identifier or slug | |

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

## `deleteWorkspaceDocument()`

```php
deleteWorkspaceDocument($workspaceId, $documentId): \Gopad\Model\Notification
```

Delete a specific document of a workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspaceId = 'workspaceId_example'; // string | A workspace identifier or slug
$documentId = 'documentId_example'; // string | A document identifier or slug

try {
    $result = $apiInstance->deleteWorkspaceDocument($workspaceId, $documentId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->deleteWorkspaceDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspaceId** | **string**| A workspace identifier or slug | |
| **documentId** | **string**| A document identifier or slug | |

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

## `listWorkspaceDocuments()`

```php
listWorkspaceDocuments($workspaceId, $search, $sort, $order, $limit, $offset): \Gopad\Model\ListWorkspaceDocuments200Response
```

Fetch all documents of a workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspaceId = 'workspaceId_example'; // string | A workspace identifier or slug
$search = 'search_example'; // string | Search query
$sort = 'sort_example'; // string | Sorting column
$order = 'asc'; // string | Sorting order
$limit = 100; // int | Paging limit
$offset = 0; // int | Paging offset

try {
    $result = $apiInstance->listWorkspaceDocuments($workspaceId, $search, $sort, $order, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->listWorkspaceDocuments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspaceId** | **string**| A workspace identifier or slug | |
| **search** | **string**| Search query | [optional] |
| **sort** | **string**| Sorting column | [optional] |
| **order** | **string**| Sorting order | [optional] [default to &#39;asc&#39;] |
| **limit** | **int**| Paging limit | [optional] [default to 100] |
| **offset** | **int**| Paging offset | [optional] [default to 0] |

### Return type

[**\Gopad\Model\ListWorkspaceDocuments200Response**](../Model/ListWorkspaceDocuments200Response.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listWorkspaces()`

```php
listWorkspaces($search, $sort, $order, $limit, $offset): \Gopad\Model\ListWorkspaces200Response
```

Fetch all available workspaces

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


$apiInstance = new Gopad\Api\WorkspaceApi(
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
    $result = $apiInstance->listWorkspaces($search, $sort, $order, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->listWorkspaces: ', $e->getMessage(), PHP_EOL;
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

[**\Gopad\Model\ListWorkspaces200Response**](../Model/ListWorkspaces200Response.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `showWorkspace()`

```php
showWorkspace($workspaceId): \Gopad\Model\Workspace
```

Fetch a specific workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspaceId = 'workspaceId_example'; // string | A workspace identifier or slug

try {
    $result = $apiInstance->showWorkspace($workspaceId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->showWorkspace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspaceId** | **string**| A workspace identifier or slug | |

### Return type

[**\Gopad\Model\Workspace**](../Model/Workspace.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `showWorkspaceDocument()`

```php
showWorkspaceDocument($workspaceId, $documentId): \Gopad\Model\Document
```

Fetch a specific document of a workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspaceId = 'workspaceId_example'; // string | A workspace identifier or slug
$documentId = 'documentId_example'; // string | A document identifier or slug

try {
    $result = $apiInstance->showWorkspaceDocument($workspaceId, $documentId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->showWorkspaceDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspaceId** | **string**| A workspace identifier or slug | |
| **documentId** | **string**| A document identifier or slug | |

### Return type

[**\Gopad\Model\Document**](../Model/Document.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateWorkspace()`

```php
updateWorkspace($workspaceId, $createGroupRequest): \Gopad\Model\Workspace
```

Update a specific workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspaceId = 'workspaceId_example'; // string | A workspace identifier or slug
$createGroupRequest = new \Gopad\Model\CreateGroupRequest(); // \Gopad\Model\CreateGroupRequest | The workspace data to update

try {
    $result = $apiInstance->updateWorkspace($workspaceId, $createGroupRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->updateWorkspace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspaceId** | **string**| A workspace identifier or slug | |
| **createGroupRequest** | [**\Gopad\Model\CreateGroupRequest**](../Model/CreateGroupRequest.md)| The workspace data to update | |

### Return type

[**\Gopad\Model\Workspace**](../Model/Workspace.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateWorkspaceDocument()`

```php
updateWorkspaceDocument($workspaceId, $documentId, $createWorkspaceDocumentRequest): \Gopad\Model\Document
```

Update a specific document of a workspace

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


$apiInstance = new Gopad\Api\WorkspaceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspaceId = 'workspaceId_example'; // string | A workspace identifier or slug
$documentId = 'documentId_example'; // string | A document identifier or slug
$createWorkspaceDocumentRequest = new \Gopad\Model\CreateWorkspaceDocumentRequest(); // \Gopad\Model\CreateWorkspaceDocumentRequest | The document data to update

try {
    $result = $apiInstance->updateWorkspaceDocument($workspaceId, $documentId, $createWorkspaceDocumentRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceApi->updateWorkspaceDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspaceId** | **string**| A workspace identifier or slug | |
| **documentId** | **string**| A document identifier or slug | |
| **createWorkspaceDocumentRequest** | [**\Gopad\Model\CreateWorkspaceDocumentRequest**](../Model/CreateWorkspaceDocumentRequest.md)| The document data to update | |

### Return type

[**\Gopad\Model\Document**](../Model/Document.md)

### Authorization

[Header](../../README.md#Header), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
