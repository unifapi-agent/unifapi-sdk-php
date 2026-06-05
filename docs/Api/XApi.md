# Unifapi\\Sdk\XApi

All URIs are relative to https://api.unifapi.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**xAutocompleteGet()**](XApi.md#xAutocompleteGet) | **GET** /x/autocomplete | Autocomplete X users, topics, hashtags, and cashtags |
| [**xCommunitiesIdAboutGet()**](XApi.md#xCommunitiesIdAboutGet) | **GET** /x/communities/{id}/about | Get an X Community about timeline |
| [**xCommunitiesIdGet()**](XApi.md#xCommunitiesIdGet) | **GET** /x/communities/{id} | Get X Community by ID |
| [**xCommunitiesIdMediaGet()**](XApi.md#xCommunitiesIdMediaGet) | **GET** /x/communities/{id}/media | Get media Posts from an X Community |
| [**xCommunitiesIdMemberSearchGet()**](XApi.md#xCommunitiesIdMemberSearchGet) | **GET** /x/communities/{id}/member_search | Search members in an X Community |
| [**xCommunitiesIdMembersGet()**](XApi.md#xCommunitiesIdMembersGet) | **GET** /x/communities/{id}/members | Get members of an X Community |
| [**xCommunitiesIdModeratorsGet()**](XApi.md#xCommunitiesIdModeratorsGet) | **GET** /x/communities/{id}/moderators | Get moderators of an X Community |
| [**xCommunitiesIdTweetsGet()**](XApi.md#xCommunitiesIdTweetsGet) | **GET** /x/communities/{id}/tweets | Get Posts from an X Community |
| [**xCommunitiesSearchGet()**](XApi.md#xCommunitiesSearchGet) | **GET** /x/communities/search | Search X Communities |
| [**xFriendshipsShowGet()**](XApi.md#xFriendshipsShowGet) | **GET** /x/friendships/show | Check whether one X user follows another |
| [**xListsIdFollowersGet()**](XApi.md#xListsIdFollowersGet) | **GET** /x/lists/{id}/followers | Get followers/subscribers of an X List |
| [**xListsIdMembersGet()**](XApi.md#xListsIdMembersGet) | **GET** /x/lists/{id}/members | Get members of an X List |
| [**xListsIdTweetsGet()**](XApi.md#xListsIdTweetsGet) | **GET** /x/lists/{id}/tweets | Get Posts from an X List |
| [**xListsSearchGet()**](XApi.md#xListsSearchGet) | **GET** /x/lists/search | Search X Lists |
| [**xTrendsByWoeidWoeidGet()**](XApi.md#xTrendsByWoeidWoeidGet) | **GET** /x/trends/by/woeid/{woeid} | Get X trends by WOEID |
| [**xTweetsGet()**](XApi.md#xTweetsGet) | **GET** /x/tweets | Get X Posts by IDs |
| [**xTweetsIdArticleGet()**](XApi.md#xTweetsIdArticleGet) | **GET** /x/tweets/{id}/article | Get the article-style payload for an X Post |
| [**xTweetsIdGet()**](XApi.md#xTweetsIdGet) | **GET** /x/tweets/{id} | Get X Post by ID |
| [**xTweetsIdLikingUsersGet()**](XApi.md#xTweetsIdLikingUsersGet) | **GET** /x/tweets/{id}/liking_users | Get users who liked an X Post |
| [**xTweetsIdQuoteTweetsGet()**](XApi.md#xTweetsIdQuoteTweetsGet) | **GET** /x/tweets/{id}/quote_tweets | Get quote Posts for an X Post |
| [**xTweetsIdRetweetedByGet()**](XApi.md#xTweetsIdRetweetedByGet) | **GET** /x/tweets/{id}/retweeted_by | Get users who reposted an X Post |
| [**xTweetsIdTranslationGet()**](XApi.md#xTweetsIdTranslationGet) | **GET** /x/tweets/{id}/translation | Translate an X Post |
| [**xTweetsSearchRecentGet()**](XApi.md#xTweetsSearchRecentGet) | **GET** /x/tweets/search/recent | Search recent X Posts |
| [**xUsersByGet()**](XApi.md#xUsersByGet) | **GET** /x/users/by | Get X users by usernames |
| [**xUsersByUsernameUsernameGet()**](XApi.md#xUsersByUsernameUsernameGet) | **GET** /x/users/by/username/{username} | Get X user by username |
| [**xUsersGet()**](XApi.md#xUsersGet) | **GET** /x/users | Get X users by IDs |
| [**xUsersIdFollowersGet()**](XApi.md#xUsersIdFollowersGet) | **GET** /x/users/{id}/followers | Get an X user&#39;s followers |
| [**xUsersIdFollowersIdsGet()**](XApi.md#xUsersIdFollowersIdsGet) | **GET** /x/users/{id}/followers/ids | Get follower IDs for an X user |
| [**xUsersIdFollowingGet()**](XApi.md#xUsersIdFollowingGet) | **GET** /x/users/{id}/following | Get users followed by an X user |
| [**xUsersIdFollowingIdsGet()**](XApi.md#xUsersIdFollowingIdsGet) | **GET** /x/users/{id}/following/ids | Get following IDs for an X user |
| [**xUsersIdGet()**](XApi.md#xUsersIdGet) | **GET** /x/users/{id} | Get X user by ID |
| [**xUsersIdLikedTweetsGet()**](XApi.md#xUsersIdLikedTweetsGet) | **GET** /x/users/{id}/liked_tweets | Get Posts liked by an X user |
| [**xUsersIdProfileTranslationGet()**](XApi.md#xUsersIdProfileTranslationGet) | **GET** /x/users/{id}/profile_translation | Translate an X user profile |
| [**xUsersIdTweetsGet()**](XApi.md#xUsersIdTweetsGet) | **GET** /x/users/{id}/tweets | Get Posts authored by an X user |
| [**xUsersIdVerifiedFollowersGet()**](XApi.md#xUsersIdVerifiedFollowersGet) | **GET** /x/users/{id}/verified_followers | Get verified followers for an X user |


## `xAutocompleteGet()`

```php
xAutocompleteGet($query): \Unifapi\\Sdk\Model\XAutocompleteGet200Response
```

Autocomplete X users, topics, hashtags, and cashtags

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$query = 'query_example'; // string

try {
    $result = $apiInstance->xAutocompleteGet($query);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xAutocompleteGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **query** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\XAutocompleteGet200Response**](../Model/XAutocompleteGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xCommunitiesIdAboutGet()`

```php
xCommunitiesIdAboutGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response
```

Get an X Community about timeline

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xCommunitiesIdAboutGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xCommunitiesIdAboutGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response**](../Model/XCommunitiesIdAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xCommunitiesIdGet()`

```php
xCommunitiesIdGet($id, $community_fields): \Unifapi\\Sdk\Model\XCommunitiesIdGet200Response
```

Get X Community by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$community_fields = 'community_fields_example'; // string

try {
    $result = $apiInstance->xCommunitiesIdGet($id, $community_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xCommunitiesIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **community_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdGet200Response**](../Model/XCommunitiesIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xCommunitiesIdMediaGet()`

```php
xCommunitiesIdMediaGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response
```

Get media Posts from an X Community

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xCommunitiesIdMediaGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xCommunitiesIdMediaGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response**](../Model/XCommunitiesIdAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xCommunitiesIdMemberSearchGet()`

```php
xCommunitiesIdMemberSearchGet($id, $query, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Search members in an X Community

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$query = 'query_example'; // string
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xCommunitiesIdMemberSearchGet($id, $query, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xCommunitiesIdMemberSearchGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **query** | **string**|  | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xCommunitiesIdMembersGet()`

```php
xCommunitiesIdMembersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get members of an X Community

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xCommunitiesIdMembersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xCommunitiesIdMembersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xCommunitiesIdModeratorsGet()`

```php
xCommunitiesIdModeratorsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get moderators of an X Community

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xCommunitiesIdModeratorsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xCommunitiesIdModeratorsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xCommunitiesIdTweetsGet()`

```php
xCommunitiesIdTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response
```

Get Posts from an X Community

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xCommunitiesIdTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xCommunitiesIdTweetsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response**](../Model/XCommunitiesIdAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xCommunitiesSearchGet()`

```php
xCommunitiesSearchGet($query, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results, $community_fields): \Unifapi\\Sdk\Model\XCommunitiesSearchGet200Response
```

Search X Communities

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$query = 'query_example'; // string
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int
$community_fields = 'community_fields_example'; // string

try {
    $result = $apiInstance->xCommunitiesSearchGet($query, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results, $community_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xCommunitiesSearchGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **query** | **string**|  | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |
| **community_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesSearchGet200Response**](../Model/XCommunitiesSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xFriendshipsShowGet()`

```php
xFriendshipsShowGet($source_id, $target_id, $source_screen_name, $target_screen_name): \Unifapi\\Sdk\Model\XFriendshipsShowGet200Response
```

Check whether one X user follows another

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$source_id = 'source_id_example'; // string
$target_id = 'target_id_example'; // string
$source_screen_name = 'source_screen_name_example'; // string
$target_screen_name = 'target_screen_name_example'; // string

try {
    $result = $apiInstance->xFriendshipsShowGet($source_id, $target_id, $source_screen_name, $target_screen_name);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xFriendshipsShowGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **source_id** | **string**|  | [optional] |
| **target_id** | **string**|  | [optional] |
| **source_screen_name** | **string**|  | [optional] |
| **target_screen_name** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XFriendshipsShowGet200Response**](../Model/XFriendshipsShowGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xListsIdFollowersGet()`

```php
xListsIdFollowersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get followers/subscribers of an X List

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xListsIdFollowersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xListsIdFollowersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xListsIdMembersGet()`

```php
xListsIdMembersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get members of an X List

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xListsIdMembersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xListsIdMembersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xListsIdTweetsGet()`

```php
xListsIdTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response
```

Get Posts from an X List

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xListsIdTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xListsIdTweetsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response**](../Model/XCommunitiesIdAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xListsSearchGet()`

```php
xListsSearchGet($query, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XListsSearchGet200Response
```

Search X Lists

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$query = 'query_example'; // string
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xListsSearchGet($query, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xListsSearchGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **query** | **string**|  | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XListsSearchGet200Response**](../Model/XListsSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTrendsByWoeidWoeidGet()`

```php
xTrendsByWoeidWoeidGet($woeid, $max_trends, $trend_fields): \Unifapi\\Sdk\Model\XTrendsByWoeidWoeidGet200Response
```

Get X trends by WOEID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$woeid = 'woeid_example'; // string
$max_trends = 56; // int
$trend_fields = 'trend_fields_example'; // string

try {
    $result = $apiInstance->xTrendsByWoeidWoeidGet($woeid, $max_trends, $trend_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTrendsByWoeidWoeidGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **woeid** | **string**|  | |
| **max_trends** | **int**|  | [optional] |
| **trend_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XTrendsByWoeidWoeidGet200Response**](../Model/XTrendsByWoeidWoeidGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTweetsGet()`

```php
xTweetsGet($ids, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields): \Unifapi\\Sdk\Model\XTweetsGet200Response
```

Get X Posts by IDs

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ids = 'ids_example'; // string | Comma-separated resource ids.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string

try {
    $result = $apiInstance->xTweetsGet($ids, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTweetsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ids** | **string**| Comma-separated resource ids. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XTweetsGet200Response**](../Model/XTweetsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTweetsIdArticleGet()`

```php
xTweetsIdArticleGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields): \Unifapi\\Sdk\Model\XTweetsIdArticleGet200Response
```

Get the article-style payload for an X Post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string

try {
    $result = $apiInstance->xTweetsIdArticleGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTweetsIdArticleGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XTweetsIdArticleGet200Response**](../Model/XTweetsIdArticleGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTweetsIdGet()`

```php
xTweetsIdGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields): \Unifapi\\Sdk\Model\XTweetsIdGet200Response
```

Get X Post by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string

try {
    $result = $apiInstance->xTweetsIdGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTweetsIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XTweetsIdGet200Response**](../Model/XTweetsIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTweetsIdLikingUsersGet()`

```php
xTweetsIdLikingUsersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get users who liked an X Post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xTweetsIdLikingUsersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTweetsIdLikingUsersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTweetsIdQuoteTweetsGet()`

```php
xTweetsIdQuoteTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response
```

Get quote Posts for an X Post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xTweetsIdQuoteTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTweetsIdQuoteTweetsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response**](../Model/XCommunitiesIdAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTweetsIdRetweetedByGet()`

```php
xTweetsIdRetweetedByGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get users who reposted an X Post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xTweetsIdRetweetedByGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTweetsIdRetweetedByGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTweetsIdTranslationGet()`

```php
xTweetsIdTranslationGet($id, $language): \Unifapi\\Sdk\Model\XTweetsIdTranslationGet200Response
```

Translate an X Post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$language = 'language_example'; // string

try {
    $result = $apiInstance->xTweetsIdTranslationGet($id, $language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTweetsIdTranslationGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **language** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\XTweetsIdTranslationGet200Response**](../Model/XTweetsIdTranslationGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xTweetsSearchRecentGet()`

```php
xTweetsSearchRecentGet($query, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response
```

Search recent X Posts

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$query = 'query_example'; // string | Recent search query.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xTweetsSearchRecentGet($query, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xTweetsSearchRecentGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **query** | **string**| Recent search query. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response**](../Model/XCommunitiesIdAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersByGet()`

```php
xUsersByGet($usernames, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields): \Unifapi\\Sdk\Model\XUsersByGet200Response
```

Get X users by usernames

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$usernames = 'usernames_example'; // string | Comma-separated usernames.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string

try {
    $result = $apiInstance->xUsersByGet($usernames, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersByGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **usernames** | **string**| Comma-separated usernames. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XUsersByGet200Response**](../Model/XUsersByGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersByUsernameUsernameGet()`

```php
xUsersByUsernameUsernameGet($username, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields): \Unifapi\\Sdk\Model\XUsersIdGet200Response
```

Get X user by username

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string | X handle without the leading `@`.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string

try {
    $result = $apiInstance->xUsersByUsernameUsernameGet($username, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersByUsernameUsernameGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| X handle without the leading &#x60;@&#x60;. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XUsersIdGet200Response**](../Model/XUsersIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersGet()`

```php
xUsersGet($ids, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields): \Unifapi\\Sdk\Model\XUsersByGet200Response
```

Get X users by IDs

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ids = 'ids_example'; // string | Comma-separated resource ids.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string

try {
    $result = $apiInstance->xUsersGet($ids, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ids** | **string**| Comma-separated resource ids. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XUsersByGet200Response**](../Model/XUsersByGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdFollowersGet()`

```php
xUsersIdFollowersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get an X user's followers

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xUsersIdFollowersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdFollowersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdFollowersIdsGet()`

```php
xUsersIdFollowersIdsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XUsersIdFollowersIdsGet200Response
```

Get follower IDs for an X user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xUsersIdFollowersIdsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdFollowersIdsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XUsersIdFollowersIdsGet200Response**](../Model/XUsersIdFollowersIdsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdFollowingGet()`

```php
xUsersIdFollowingGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get users followed by an X user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xUsersIdFollowingGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdFollowingGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdFollowingIdsGet()`

```php
xUsersIdFollowingIdsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XUsersIdFollowersIdsGet200Response
```

Get following IDs for an X user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xUsersIdFollowingIdsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdFollowingIdsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XUsersIdFollowersIdsGet200Response**](../Model/XUsersIdFollowersIdsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdGet()`

```php
xUsersIdGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields): \Unifapi\\Sdk\Model\XUsersIdGet200Response
```

Get X user by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string

try {
    $result = $apiInstance->xUsersIdGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XUsersIdGet200Response**](../Model/XUsersIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdLikedTweetsGet()`

```php
xUsersIdLikedTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response
```

Get Posts liked by an X user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xUsersIdLikedTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdLikedTweetsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response**](../Model/XCommunitiesIdAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdProfileTranslationGet()`

```php
xUsersIdProfileTranslationGet($id, $language): \Unifapi\\Sdk\Model\XTweetsIdTranslationGet200Response
```

Translate an X user profile

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$language = 'language_example'; // string

try {
    $result = $apiInstance->xUsersIdProfileTranslationGet($id, $language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdProfileTranslationGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **language** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\XTweetsIdTranslationGet200Response**](../Model/XTweetsIdTranslationGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdTweetsGet()`

```php
xUsersIdTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results, $exclude): \Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response
```

Get Posts authored by an X user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int
$exclude = 'exclude_example'; // string | Comma-separated X timeline exclusions, e.g. `replies`.

try {
    $result = $apiInstance->xUsersIdTweetsGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results, $exclude);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdTweetsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |
| **exclude** | **string**| Comma-separated X timeline exclusions, e.g. &#x60;replies&#x60;. | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdAboutGet200Response**](../Model/XCommunitiesIdAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `xUsersIdVerifiedFollowersGet()`

```php
xUsersIdVerifiedFollowersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results): \Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response
```

Get verified followers for an X user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\XApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | X resource id.
$expansions = 'expansions_example'; // string
$tweet_fields = 'tweet_fields_example'; // string
$user_fields = 'user_fields_example'; // string
$media_fields = 'media_fields_example'; // string
$place_fields = 'place_fields_example'; // string
$poll_fields = 'poll_fields_example'; // string
$pagination_token = 'pagination_token_example'; // string
$next_token = 'next_token_example'; // string
$max_results = 56; // int

try {
    $result = $apiInstance->xUsersIdVerifiedFollowersGet($id, $expansions, $tweet_fields, $user_fields, $media_fields, $place_fields, $poll_fields, $pagination_token, $next_token, $max_results);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling XApi->xUsersIdVerifiedFollowersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| X resource id. | |
| **expansions** | **string**|  | [optional] |
| **tweet_fields** | **string**|  | [optional] |
| **user_fields** | **string**|  | [optional] |
| **media_fields** | **string**|  | [optional] |
| **place_fields** | **string**|  | [optional] |
| **poll_fields** | **string**|  | [optional] |
| **pagination_token** | **string**|  | [optional] |
| **next_token** | **string**|  | [optional] |
| **max_results** | **int**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\XCommunitiesIdMemberSearchGet200Response**](../Model/XCommunitiesIdMemberSearchGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
