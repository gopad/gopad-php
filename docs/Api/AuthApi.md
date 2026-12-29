# Gopad\AuthApi



All URIs are relative to https://try.gopad.eu/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**showAuthConfig()**](AuthApi.md#showAuthConfig) | **GET** /auth/config | Fetch how a client signs in at the identity provider |


## `showAuthConfig()`

```php
showAuthConfig(): \Gopad\Model\AuthConfig
```

Fetch how a client signs in at the identity provider

Public. Lists the OpenID Connect issuers a browser can sign in at and the public client id to use with the authorization code flow and PKCE. Gopad itself holds no sessions, the client sends the token it got from the issuer as bearer token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Gopad\Api\AuthApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->showAuthConfig();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthApi->showAuthConfig: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Gopad\Model\AuthConfig**](../Model/AuthConfig.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
