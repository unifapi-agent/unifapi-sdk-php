# Unifapi\\Sdk\YoutubeApi

All URIs are relative to https://api.unifapi.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**youtubeChannelsChannelIdGet()**](YoutubeApi.md#youtubeChannelsChannelIdGet) | **GET** /youtube/channels/{channel_id} | Get a YouTube channel by id |
| [**youtubeChannelsChannelIdShortsGet()**](YoutubeApi.md#youtubeChannelsChannelIdShortsGet) | **GET** /youtube/channels/{channel_id}/shorts | List Shorts uploaded by a YouTube channel |
| [**youtubeChannelsChannelIdVideosGet()**](YoutubeApi.md#youtubeChannelsChannelIdVideosGet) | **GET** /youtube/channels/{channel_id}/videos | List videos uploaded by a YouTube channel |
| [**youtubeResolveChannelIdGet()**](YoutubeApi.md#youtubeResolveChannelIdGet) | **GET** /youtube/resolve/channel-id | Resolve a YouTube channel URL to its UC… channel id |
| [**youtubeSearchGet()**](YoutubeApi.md#youtubeSearchGet) | **GET** /youtube/search | Search YouTube videos by keyword |
| [**youtubeTrendingGet()**](YoutubeApi.md#youtubeTrendingGet) | **GET** /youtube/trending | Browse YouTube&#39;s trending videos |
| [**youtubeVideosVideoIdGet()**](YoutubeApi.md#youtubeVideosVideoIdGet) | **GET** /youtube/videos/{video_id} | Get a YouTube video by id |
| [**youtubeVideosVideoIdRelatedGet()**](YoutubeApi.md#youtubeVideosVideoIdRelatedGet) | **GET** /youtube/videos/{video_id}/related | List YouTube videos related to a given video |


## `youtubeChannelsChannelIdGet()`

```php
youtubeChannelsChannelIdGet($channel_id): \Unifapi\\Sdk\Model\YoutubeChannelsChannelIdGet200Response
```

Get a YouTube channel by id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\YoutubeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$channel_id = 'channel_id_example'; // string | YouTube channel id (`UCxxx...`).

try {
    $result = $apiInstance->youtubeChannelsChannelIdGet($channel_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling YoutubeApi->youtubeChannelsChannelIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **channel_id** | **string**| YouTube channel id (&#x60;UCxxx...&#x60;). | |

### Return type

[**\Unifapi\\Sdk\Model\YoutubeChannelsChannelIdGet200Response**](../Model/YoutubeChannelsChannelIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `youtubeChannelsChannelIdShortsGet()`

```php
youtubeChannelsChannelIdShortsGet($channel_id, $cursor): \Unifapi\\Sdk\Model\YoutubeChannelsChannelIdShortsGet200Response
```

List Shorts uploaded by a YouTube channel

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\YoutubeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$channel_id = 'channel_id_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->youtubeChannelsChannelIdShortsGet($channel_id, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling YoutubeApi->youtubeChannelsChannelIdShortsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **channel_id** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\YoutubeChannelsChannelIdShortsGet200Response**](../Model/YoutubeChannelsChannelIdShortsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `youtubeChannelsChannelIdVideosGet()`

```php
youtubeChannelsChannelIdVideosGet($channel_id, $cursor): \Unifapi\\Sdk\Model\YoutubeChannelsChannelIdShortsGet200Response
```

List videos uploaded by a YouTube channel

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\YoutubeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$channel_id = 'channel_id_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->youtubeChannelsChannelIdVideosGet($channel_id, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling YoutubeApi->youtubeChannelsChannelIdVideosGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **channel_id** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\YoutubeChannelsChannelIdShortsGet200Response**](../Model/YoutubeChannelsChannelIdShortsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `youtubeResolveChannelIdGet()`

```php
youtubeResolveChannelIdGet($url): \Unifapi\\Sdk\Model\YoutubeResolveChannelIdGet200Response
```

Resolve a YouTube channel URL to its UC… channel id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\YoutubeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$url = 'url_example'; // string | Full channel URL — supports `youtube.com/@handle`, `/channel/UC…`, `/c/name`.

try {
    $result = $apiInstance->youtubeResolveChannelIdGet($url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling YoutubeApi->youtubeResolveChannelIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **url** | **string**| Full channel URL — supports &#x60;youtube.com/@handle&#x60;, &#x60;/channel/UC…&#x60;, &#x60;/c/name&#x60;. | |

### Return type

[**\Unifapi\\Sdk\Model\YoutubeResolveChannelIdGet200Response**](../Model/YoutubeResolveChannelIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `youtubeSearchGet()`

```php
youtubeSearchGet($q, $cursor): \Unifapi\\Sdk\Model\YoutubeChannelsChannelIdShortsGet200Response
```

Search YouTube videos by keyword

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\YoutubeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string | Search keyword.
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->youtubeSearchGet($q, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling YoutubeApi->youtubeSearchGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **q** | **string**| Search keyword. | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\YoutubeChannelsChannelIdShortsGet200Response**](../Model/YoutubeChannelsChannelIdShortsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `youtubeTrendingGet()`

```php
youtubeTrendingGet($language_code): \Unifapi\\Sdk\Model\YoutubeTrendingGet200Response
```

Browse YouTube's trending videos

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\YoutubeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$language_code = 'language_code_example'; // string | Optional language code, e.g. `en`.

try {
    $result = $apiInstance->youtubeTrendingGet($language_code);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling YoutubeApi->youtubeTrendingGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **language_code** | **string**| Optional language code, e.g. &#x60;en&#x60;. | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\YoutubeTrendingGet200Response**](../Model/YoutubeTrendingGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `youtubeVideosVideoIdGet()`

```php
youtubeVideosVideoIdGet($video_id): \Unifapi\\Sdk\Model\YoutubeVideosVideoIdGet200Response
```

Get a YouTube video by id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\YoutubeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$video_id = 'video_id_example'; // string | YouTube video id, e.g. `oaSNBz4qMQY`.

try {
    $result = $apiInstance->youtubeVideosVideoIdGet($video_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling YoutubeApi->youtubeVideosVideoIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **video_id** | **string**| YouTube video id, e.g. &#x60;oaSNBz4qMQY&#x60;. | |

### Return type

[**\Unifapi\\Sdk\Model\YoutubeVideosVideoIdGet200Response**](../Model/YoutubeVideosVideoIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `youtubeVideosVideoIdRelatedGet()`

```php
youtubeVideosVideoIdRelatedGet($video_id, $cursor): \Unifapi\\Sdk\Model\YoutubeChannelsChannelIdShortsGet200Response
```

List YouTube videos related to a given video

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\YoutubeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$video_id = 'video_id_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->youtubeVideosVideoIdRelatedGet($video_id, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling YoutubeApi->youtubeVideosVideoIdRelatedGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **video_id** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\YoutubeChannelsChannelIdShortsGet200Response**](../Model/YoutubeChannelsChannelIdShortsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
