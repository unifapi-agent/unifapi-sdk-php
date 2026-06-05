# Unifapi\\Sdk\MapsApi

All URIs are relative to https://api.unifapi.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**mapsSearchPost()**](MapsApi.md#mapsSearchPost) | **POST** /maps/search | Search Maps |


## `mapsSearchPost()`

```php
mapsSearchPost($maps_search_request): \Unifapi\\Sdk\Model\MapsSearchPost200Response
```

Search Maps

Run one live Maps search and receive ranked local business listings for a query, including title, address, rating, category, phone, coordinates, and place id.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\MapsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$maps_search_request = new \Unifapi\\Sdk\Model\MapsSearchRequest(); // \Unifapi\\Sdk\Model\MapsSearchRequest

try {
    $result = $apiInstance->mapsSearchPost($maps_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MapsApi->mapsSearchPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **maps_search_request** | [**\Unifapi\\Sdk\Model\MapsSearchRequest**](../Model/MapsSearchRequest.md)|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\MapsSearchPost200Response**](../Model/MapsSearchPost200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
