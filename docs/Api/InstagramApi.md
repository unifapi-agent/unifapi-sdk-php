# Unifapi\\Sdk\InstagramApi

All URIs are relative to https://api.unifapi.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**instagramExploreGet()**](InstagramApi.md#instagramExploreGet) | **GET** /instagram/explore | Browse Instagram&#39;s Explore feed |
| [**instagramLocationsIdGet()**](InstagramApi.md#instagramLocationsIdGet) | **GET** /instagram/locations/{id} | Get an Instagram location by id |
| [**instagramLocationsIdNearbyGet()**](InstagramApi.md#instagramLocationsIdNearbyGet) | **GET** /instagram/locations/{id}/nearby | List Instagram locations geographically near a given location |
| [**instagramLocationsIdPostsGet()**](InstagramApi.md#instagramLocationsIdPostsGet) | **GET** /instagram/locations/{id}/posts | List posts tagged with an Instagram location |
| [**instagramPostsShortcodeCommentsCommentIdRepliesGet()**](InstagramApi.md#instagramPostsShortcodeCommentsCommentIdRepliesGet) | **GET** /instagram/posts/{shortcode}/comments/{commentId}/replies | List replies to an Instagram comment |
| [**instagramPostsShortcodeCommentsGet()**](InstagramApi.md#instagramPostsShortcodeCommentsGet) | **GET** /instagram/posts/{shortcode}/comments | List comments on an Instagram post |
| [**instagramPostsShortcodeGet()**](InstagramApi.md#instagramPostsShortcodeGet) | **GET** /instagram/posts/{shortcode} | Get an Instagram post (photo / video / carousel / reel) by shortcode |
| [**instagramReelsRecommendedGet()**](InstagramApi.md#instagramReelsRecommendedGet) | **GET** /instagram/reels/recommended | Browse Instagram&#39;s recommended Reels feed |
| [**instagramResolveMediaIdGet()**](InstagramApi.md#instagramResolveMediaIdGet) | **GET** /instagram/resolve/media-id | Convert an Instagram post shortcode into its numeric media_id |
| [**instagramResolveShortcodeFromMediaGet()**](InstagramApi.md#instagramResolveShortcodeFromMediaGet) | **GET** /instagram/resolve/shortcode-from-media | Convert an Instagram numeric media_id into its shortcode |
| [**instagramResolveShortcodeGet()**](InstagramApi.md#instagramResolveShortcodeGet) | **GET** /instagram/resolve/shortcode | Extract a post shortcode from an Instagram URL |
| [**instagramResolveUserIdGet()**](InstagramApi.md#instagramResolveUserIdGet) | **GET** /instagram/resolve/user-id | Convert an Instagram username into its numeric user_id (pk) |
| [**instagramSearchGet()**](InstagramApi.md#instagramSearchGet) | **GET** /instagram/search | Cross-type Instagram search (posts/reels) |
| [**instagramUsersUsernameFollowersGet()**](InstagramApi.md#instagramUsersUsernameFollowersGet) | **GET** /instagram/users/{username}/followers | List followers of an Instagram user |
| [**instagramUsersUsernameFollowingGet()**](InstagramApi.md#instagramUsersUsernameFollowingGet) | **GET** /instagram/users/{username}/following | List accounts an Instagram user follows |
| [**instagramUsersUsernameFormerUsernamesGet()**](InstagramApi.md#instagramUsersUsernameFormerUsernamesGet) | **GET** /instagram/users/{username}/former-usernames | List former usernames for an Instagram user |
| [**instagramUsersUsernameGet()**](InstagramApi.md#instagramUsersUsernameGet) | **GET** /instagram/users/{username} | Get an Instagram user profile by username |
| [**instagramUsersUsernameHighlightsGet()**](InstagramApi.md#instagramUsersUsernameHighlightsGet) | **GET** /instagram/users/{username}/highlights | List Instagram highlight reels for a user (metadata only) |
| [**instagramUsersUsernamePostsGet()**](InstagramApi.md#instagramUsersUsernamePostsGet) | **GET** /instagram/users/{username}/posts | List feed posts authored by an Instagram user |
| [**instagramUsersUsernameReelsGet()**](InstagramApi.md#instagramUsersUsernameReelsGet) | **GET** /instagram/users/{username}/reels | List reels authored by an Instagram user |
| [**instagramUsersUsernameStoriesGet()**](InstagramApi.md#instagramUsersUsernameStoriesGet) | **GET** /instagram/users/{username}/stories | List active Instagram stories for a user |
| [**instagramUsersUsernameTaggedPostsGet()**](InstagramApi.md#instagramUsersUsernameTaggedPostsGet) | **GET** /instagram/users/{username}/tagged-posts | List posts an Instagram user is tagged in |


## `instagramExploreGet()`

```php
instagramExploreGet($cursor): \Unifapi\\Sdk\Model\InstagramExploreGet200Response
```

Browse Instagram's Explore feed

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramExploreGet($cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramExploreGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramExploreGet200Response**](../Model/InstagramExploreGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramLocationsIdGet()`

```php
instagramLocationsIdGet($id): \Unifapi\\Sdk\Model\InstagramLocationsIdGet200Response
```

Get an Instagram location by id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Numeric Instagram location id.

try {
    $result = $apiInstance->instagramLocationsIdGet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramLocationsIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Numeric Instagram location id. | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramLocationsIdGet200Response**](../Model/InstagramLocationsIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramLocationsIdNearbyGet()`

```php
instagramLocationsIdNearbyGet($id): \Unifapi\\Sdk\Model\InstagramLocationsIdNearbyGet200Response
```

List Instagram locations geographically near a given location

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->instagramLocationsIdNearbyGet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramLocationsIdNearbyGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramLocationsIdNearbyGet200Response**](../Model/InstagramLocationsIdNearbyGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramLocationsIdPostsGet()`

```php
instagramLocationsIdPostsGet($id, $cursor, $tab): \Unifapi\\Sdk\Model\InstagramExploreGet200Response
```

List posts tagged with an Instagram location

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$cursor = 'cursor_example'; // string
$tab = 'tab_example'; // string | Which tab to fetch — `ranked` (top) or `recent` (latest).

try {
    $result = $apiInstance->instagramLocationsIdPostsGet($id, $cursor, $tab);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramLocationsIdPostsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **cursor** | **string**|  | [optional] |
| **tab** | **string**| Which tab to fetch — &#x60;ranked&#x60; (top) or &#x60;recent&#x60; (latest). | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramExploreGet200Response**](../Model/InstagramExploreGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramPostsShortcodeCommentsCommentIdRepliesGet()`

```php
instagramPostsShortcodeCommentsCommentIdRepliesGet($shortcode, $comment_id, $cursor): \Unifapi\\Sdk\Model\InstagramPostsShortcodeCommentsCommentIdRepliesGet200Response
```

List replies to an Instagram comment

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$shortcode = 'shortcode_example'; // string
$comment_id = 'comment_id_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramPostsShortcodeCommentsCommentIdRepliesGet($shortcode, $comment_id, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramPostsShortcodeCommentsCommentIdRepliesGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **shortcode** | **string**|  | |
| **comment_id** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramPostsShortcodeCommentsCommentIdRepliesGet200Response**](../Model/InstagramPostsShortcodeCommentsCommentIdRepliesGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramPostsShortcodeCommentsGet()`

```php
instagramPostsShortcodeCommentsGet($shortcode, $cursor, $sort): \Unifapi\\Sdk\Model\InstagramPostsShortcodeCommentsCommentIdRepliesGet200Response
```

List comments on an Instagram post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$shortcode = 'shortcode_example'; // string
$cursor = 'cursor_example'; // string
$sort = 'sort_example'; // string

try {
    $result = $apiInstance->instagramPostsShortcodeCommentsGet($shortcode, $cursor, $sort);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramPostsShortcodeCommentsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **shortcode** | **string**|  | |
| **cursor** | **string**|  | [optional] |
| **sort** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramPostsShortcodeCommentsCommentIdRepliesGet200Response**](../Model/InstagramPostsShortcodeCommentsCommentIdRepliesGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramPostsShortcodeGet()`

```php
instagramPostsShortcodeGet($shortcode): \Unifapi\\Sdk\Model\InstagramPostsShortcodeGet200Response
```

Get an Instagram post (photo / video / carousel / reel) by shortcode

`shortcode` is the slug from the post URL, e.g. `DUajw4YkorV` in `instagram.com/p/DUajw4YkorV/`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$shortcode = 'shortcode_example'; // string

try {
    $result = $apiInstance->instagramPostsShortcodeGet($shortcode);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramPostsShortcodeGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **shortcode** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramPostsShortcodeGet200Response**](../Model/InstagramPostsShortcodeGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramReelsRecommendedGet()`

```php
instagramReelsRecommendedGet($cursor): \Unifapi\\Sdk\Model\InstagramExploreGet200Response
```

Browse Instagram's recommended Reels feed

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramReelsRecommendedGet($cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramReelsRecommendedGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramExploreGet200Response**](../Model/InstagramExploreGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramResolveMediaIdGet()`

```php
instagramResolveMediaIdGet($shortcode): \Unifapi\\Sdk\Model\InstagramResolveMediaIdGet200Response
```

Convert an Instagram post shortcode into its numeric media_id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$shortcode = 'shortcode_example'; // string

try {
    $result = $apiInstance->instagramResolveMediaIdGet($shortcode);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramResolveMediaIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **shortcode** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramResolveMediaIdGet200Response**](../Model/InstagramResolveMediaIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramResolveShortcodeFromMediaGet()`

```php
instagramResolveShortcodeFromMediaGet($media_id): \Unifapi\\Sdk\Model\InstagramResolveMediaIdGet200Response
```

Convert an Instagram numeric media_id into its shortcode

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$media_id = 'media_id_example'; // string

try {
    $result = $apiInstance->instagramResolveShortcodeFromMediaGet($media_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramResolveShortcodeFromMediaGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **media_id** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramResolveMediaIdGet200Response**](../Model/InstagramResolveMediaIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramResolveShortcodeGet()`

```php
instagramResolveShortcodeGet($url): \Unifapi\\Sdk\Model\InstagramResolveShortcodeGet200Response
```

Extract a post shortcode from an Instagram URL

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$url = 'url_example'; // string

try {
    $result = $apiInstance->instagramResolveShortcodeGet($url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramResolveShortcodeGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **url** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramResolveShortcodeGet200Response**](../Model/InstagramResolveShortcodeGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramResolveUserIdGet()`

```php
instagramResolveUserIdGet($username): \Unifapi\\Sdk\Model\InstagramResolveUserIdGet200Response
```

Convert an Instagram username into its numeric user_id (pk)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string

try {
    $result = $apiInstance->instagramResolveUserIdGet($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramResolveUserIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramResolveUserIdGet200Response**](../Model/InstagramResolveUserIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramSearchGet()`

```php
instagramSearchGet($q, $cursor): \Unifapi\\Sdk\Model\InstagramExploreGet200Response
```

Cross-type Instagram search (posts/reels)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string | Search keyword.
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramSearchGet($q, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramSearchGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **q** | **string**| Search keyword. | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramExploreGet200Response**](../Model/InstagramExploreGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernameFollowersGet()`

```php
instagramUsersUsernameFollowersGet($username, $cursor): \Unifapi\\Sdk\Model\InstagramUsersUsernameFollowersGet200Response
```

List followers of an Instagram user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramUsersUsernameFollowersGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernameFollowersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramUsersUsernameFollowersGet200Response**](../Model/InstagramUsersUsernameFollowersGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernameFollowingGet()`

```php
instagramUsersUsernameFollowingGet($username, $cursor): \Unifapi\\Sdk\Model\InstagramUsersUsernameFollowersGet200Response
```

List accounts an Instagram user follows

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramUsersUsernameFollowingGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernameFollowingGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramUsersUsernameFollowersGet200Response**](../Model/InstagramUsersUsernameFollowersGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernameFormerUsernamesGet()`

```php
instagramUsersUsernameFormerUsernamesGet($username): \Unifapi\\Sdk\Model\InstagramUsersUsernameFormerUsernamesGet200Response
```

List former usernames for an Instagram user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string

try {
    $result = $apiInstance->instagramUsersUsernameFormerUsernamesGet($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernameFormerUsernamesGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramUsersUsernameFormerUsernamesGet200Response**](../Model/InstagramUsersUsernameFormerUsernamesGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernameGet()`

```php
instagramUsersUsernameGet($username): \Unifapi\\Sdk\Model\InstagramUsersUsernameGet200Response
```

Get an Instagram user profile by username

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string | Instagram URL slug, e.g. `instagram`

try {
    $result = $apiInstance->instagramUsersUsernameGet($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernameGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Instagram URL slug, e.g. &#x60;instagram&#x60; | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramUsersUsernameGet200Response**](../Model/InstagramUsersUsernameGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernameHighlightsGet()`

```php
instagramUsersUsernameHighlightsGet($username, $cursor): \Unifapi\\Sdk\Model\InstagramUsersUsernameHighlightsGet200Response
```

List Instagram highlight reels for a user (metadata only)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramUsersUsernameHighlightsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernameHighlightsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramUsersUsernameHighlightsGet200Response**](../Model/InstagramUsersUsernameHighlightsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernamePostsGet()`

```php
instagramUsersUsernamePostsGet($username, $cursor): \Unifapi\\Sdk\Model\InstagramExploreGet200Response
```

List feed posts authored by an Instagram user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramUsersUsernamePostsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernamePostsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramExploreGet200Response**](../Model/InstagramExploreGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernameReelsGet()`

```php
instagramUsersUsernameReelsGet($username, $cursor): \Unifapi\\Sdk\Model\InstagramExploreGet200Response
```

List reels authored by an Instagram user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramUsersUsernameReelsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernameReelsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramExploreGet200Response**](../Model/InstagramExploreGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernameStoriesGet()`

```php
instagramUsersUsernameStoriesGet($username): \Unifapi\\Sdk\Model\InstagramExploreGet200Response
```

List active Instagram stories for a user

Returns the user's currently-live story tray (empty when the user has no active stories).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string

try {
    $result = $apiInstance->instagramUsersUsernameStoriesGet($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernameStoriesGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\InstagramExploreGet200Response**](../Model/InstagramExploreGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramUsersUsernameTaggedPostsGet()`

```php
instagramUsersUsernameTaggedPostsGet($username, $cursor): \Unifapi\\Sdk\Model\InstagramExploreGet200Response
```

List posts an Instagram user is tagged in

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\InstagramApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->instagramUsersUsernameTaggedPostsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InstagramApi->instagramUsersUsernameTaggedPostsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\InstagramExploreGet200Response**](../Model/InstagramExploreGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
