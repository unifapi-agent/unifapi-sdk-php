# Unifapi\\Sdk\LocalApi

All URIs are relative to https://api.unifapi.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**localSearchPost()**](LocalApi.md#localSearchPost) | **POST** /local/search | Search Local Finder |


## `localSearchPost()`

```php
localSearchPost($local_finder_request): \Unifapi\\Sdk\Model\LocalSearchPost200Response
```

Search Local Finder

Run one live Local Finder search — the expanded local-pack listing — and receive ranked local places for a query, including title, address, rating, phone, and booking links.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LocalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$local_finder_request = new \Unifapi\\Sdk\Model\LocalFinderRequest(); // \Unifapi\\Sdk\Model\LocalFinderRequest

try {
    $result = $apiInstance->localSearchPost($local_finder_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LocalApi->localSearchPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **local_finder_request** | [**\Unifapi\\Sdk\Model\LocalFinderRequest**](../Model/LocalFinderRequest.md)|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LocalSearchPost200Response**](../Model/LocalSearchPost200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
