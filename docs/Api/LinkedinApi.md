# Unifapi\\Sdk\LinkedinApi

All URIs are relative to https://api.unifapi.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**linkedinAdsIdGet()**](LinkedinApi.md#linkedinAdsIdGet) | **GET** /linkedin/ads/{id} | Get a LinkedIn Ad Library entry by ID |
| [**linkedinCompaniesSlugAffiliatedGet()**](LinkedinApi.md#linkedinCompaniesSlugAffiliatedGet) | **GET** /linkedin/companies/{slug}/affiliated | List a LinkedIn company&#39;s affiliated pages |
| [**linkedinCompaniesSlugGet()**](LinkedinApi.md#linkedinCompaniesSlugGet) | **GET** /linkedin/companies/{slug} | Get a LinkedIn company profile by URL slug |
| [**linkedinCompaniesSlugJobCountGet()**](LinkedinApi.md#linkedinCompaniesSlugJobCountGet) | **GET** /linkedin/companies/{slug}/job-count | Get the number of active jobs at a LinkedIn company |
| [**linkedinCompaniesSlugJobsGet()**](LinkedinApi.md#linkedinCompaniesSlugJobsGet) | **GET** /linkedin/companies/{slug}/jobs | List active job postings at a LinkedIn company |
| [**linkedinCompaniesSlugMemberInsightsGet()**](LinkedinApi.md#linkedinCompaniesSlugMemberInsightsGet) | **GET** /linkedin/companies/{slug}/member-insights | Get a LinkedIn company&#39;s aggregated member insights |
| [**linkedinCompaniesSlugPeopleGet()**](LinkedinApi.md#linkedinCompaniesSlugPeopleGet) | **GET** /linkedin/companies/{slug}/people | List employees of a LinkedIn company |
| [**linkedinCompaniesSlugPostsGet()**](LinkedinApi.md#linkedinCompaniesSlugPostsGet) | **GET** /linkedin/companies/{slug}/posts | List posts published by a LinkedIn company page |
| [**linkedinGroupsIdGet()**](LinkedinApi.md#linkedinGroupsIdGet) | **GET** /linkedin/groups/{id} | Get a LinkedIn group by ID |
| [**linkedinGroupsIdPostsGet()**](LinkedinApi.md#linkedinGroupsIdPostsGet) | **GET** /linkedin/groups/{id}/posts | List posts in a LinkedIn group |
| [**linkedinJobsIdGet()**](LinkedinApi.md#linkedinJobsIdGet) | **GET** /linkedin/jobs/{id} | Get a LinkedIn job posting by ID |
| [**linkedinPostsIdCommentsCommentIdRepliesGet()**](LinkedinApi.md#linkedinPostsIdCommentsCommentIdRepliesGet) | **GET** /linkedin/posts/{id}/comments/{comment_id}/replies | List replies to a LinkedIn comment |
| [**linkedinPostsIdCommentsGet()**](LinkedinApi.md#linkedinPostsIdCommentsGet) | **GET** /linkedin/posts/{id}/comments | List top-level comments on a LinkedIn post |
| [**linkedinPostsIdGet()**](LinkedinApi.md#linkedinPostsIdGet) | **GET** /linkedin/posts/{id} | Get a LinkedIn post by ID |
| [**linkedinPostsIdReactionsGet()**](LinkedinApi.md#linkedinPostsIdReactionsGet) | **GET** /linkedin/posts/{id}/reactions | List users who reacted to a LinkedIn post |
| [**linkedinPostsIdRepostsGet()**](LinkedinApi.md#linkedinPostsIdRepostsGet) | **GET** /linkedin/posts/{id}/reposts | List reposts of a LinkedIn post |
| [**linkedinSearchAdsGet()**](LinkedinApi.md#linkedinSearchAdsGet) | **GET** /linkedin/search/ads | Search the LinkedIn Ad Library |
| [**linkedinSearchIndustriesGet()**](LinkedinApi.md#linkedinSearchIndustriesGet) | **GET** /linkedin/search/industries | Resolve a free-text industry name to LinkedIn industry IDs |
| [**linkedinSearchJobsGet()**](LinkedinApi.md#linkedinSearchJobsGet) | **GET** /linkedin/search/jobs | Search LinkedIn jobs by keyword and filters |
| [**linkedinSearchLocationsGet()**](LinkedinApi.md#linkedinSearchLocationsGet) | **GET** /linkedin/search/locations | Resolve a free-text location into LinkedIn geocode tokens |
| [**linkedinSearchPeopleGet()**](LinkedinApi.md#linkedinSearchPeopleGet) | **GET** /linkedin/search/people | Search LinkedIn people by name, title, company, etc. |
| [**linkedinSearchPostsGet()**](LinkedinApi.md#linkedinSearchPostsGet) | **GET** /linkedin/search/posts | Search LinkedIn posts by keyword |
| [**linkedinSearchSchoolsGet()**](LinkedinApi.md#linkedinSearchSchoolsGet) | **GET** /linkedin/search/schools | Search LinkedIn schools by keyword |
| [**linkedinUsersUsernameAboutGet()**](LinkedinApi.md#linkedinUsersUsernameAboutGet) | **GET** /linkedin/users/{username}/about | Get a LinkedIn profile&#39;s &#39;about&#39; metadata |
| [**linkedinUsersUsernameCertificationsGet()**](LinkedinApi.md#linkedinUsersUsernameCertificationsGet) | **GET** /linkedin/users/{username}/certifications | List a LinkedIn user&#39;s certifications |
| [**linkedinUsersUsernameCommentsGet()**](LinkedinApi.md#linkedinUsersUsernameCommentsGet) | **GET** /linkedin/users/{username}/comments | List comments authored by a LinkedIn user |
| [**linkedinUsersUsernameContactGet()**](LinkedinApi.md#linkedinUsersUsernameContactGet) | **GET** /linkedin/users/{username}/contact | Get a LinkedIn user&#39;s public contact info |
| [**linkedinUsersUsernameEducationsGet()**](LinkedinApi.md#linkedinUsersUsernameEducationsGet) | **GET** /linkedin/users/{username}/educations | List a LinkedIn user&#39;s education |
| [**linkedinUsersUsernameExperienceGet()**](LinkedinApi.md#linkedinUsersUsernameExperienceGet) | **GET** /linkedin/users/{username}/experience | List a LinkedIn user&#39;s work experience |
| [**linkedinUsersUsernameFollowerCountGet()**](LinkedinApi.md#linkedinUsersUsernameFollowerCountGet) | **GET** /linkedin/users/{username}/follower-count | Get a LinkedIn user&#39;s follower &amp; connection counts |
| [**linkedinUsersUsernameGet()**](LinkedinApi.md#linkedinUsersUsernameGet) | **GET** /linkedin/users/{username} | Get a LinkedIn user profile by URL slug |
| [**linkedinUsersUsernameHonorsGet()**](LinkedinApi.md#linkedinUsersUsernameHonorsGet) | **GET** /linkedin/users/{username}/honors | List a LinkedIn user&#39;s honors and awards |
| [**linkedinUsersUsernameImagesGet()**](LinkedinApi.md#linkedinUsersUsernameImagesGet) | **GET** /linkedin/users/{username}/images | List image posts authored by a LinkedIn user |
| [**linkedinUsersUsernameInterestsCompaniesGet()**](LinkedinApi.md#linkedinUsersUsernameInterestsCompaniesGet) | **GET** /linkedin/users/{username}/interests/companies | List companies a LinkedIn user follows |
| [**linkedinUsersUsernameInterestsGroupsGet()**](LinkedinApi.md#linkedinUsersUsernameInterestsGroupsGet) | **GET** /linkedin/users/{username}/interests/groups | List LinkedIn groups a user follows |
| [**linkedinUsersUsernamePostsGet()**](LinkedinApi.md#linkedinUsersUsernamePostsGet) | **GET** /linkedin/users/{username}/posts | List posts authored by a LinkedIn user |
| [**linkedinUsersUsernamePublicationsGet()**](LinkedinApi.md#linkedinUsersUsernamePublicationsGet) | **GET** /linkedin/users/{username}/publications | List a LinkedIn user&#39;s publications |
| [**linkedinUsersUsernameReactionsGet()**](LinkedinApi.md#linkedinUsersUsernameReactionsGet) | **GET** /linkedin/users/{username}/reactions | List reactions a LinkedIn user has placed on posts |
| [**linkedinUsersUsernameRecommendationsGet()**](LinkedinApi.md#linkedinUsersUsernameRecommendationsGet) | **GET** /linkedin/users/{username}/recommendations | List recommendations written for a LinkedIn user |
| [**linkedinUsersUsernameSkillsGet()**](LinkedinApi.md#linkedinUsersUsernameSkillsGet) | **GET** /linkedin/users/{username}/skills | List a LinkedIn user&#39;s skills |
| [**linkedinUsersUsernameVideosGet()**](LinkedinApi.md#linkedinUsersUsernameVideosGet) | **GET** /linkedin/users/{username}/videos | List video posts authored by a LinkedIn user |
| [**linkedinUsersUsernameVolunteersGet()**](LinkedinApi.md#linkedinUsersUsernameVolunteersGet) | **GET** /linkedin/users/{username}/volunteers | List a LinkedIn user&#39;s volunteer experience |


## `linkedinAdsIdGet()`

```php
linkedinAdsIdGet($id): \Unifapi\\Sdk\Model\LinkedinAdsIdGet200Response
```

Get a LinkedIn Ad Library entry by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->linkedinAdsIdGet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinAdsIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinAdsIdGet200Response**](../Model/LinkedinAdsIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinCompaniesSlugAffiliatedGet()`

```php
linkedinCompaniesSlugAffiliatedGet($slug): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugAffiliatedGet200Response
```

List a LinkedIn company's affiliated pages

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$slug = 'slug_example'; // string

try {
    $result = $apiInstance->linkedinCompaniesSlugAffiliatedGet($slug);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinCompaniesSlugAffiliatedGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugAffiliatedGet200Response**](../Model/LinkedinCompaniesSlugAffiliatedGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinCompaniesSlugGet()`

```php
linkedinCompaniesSlugGet($slug): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugGet200Response
```

Get a LinkedIn company profile by URL slug

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$slug = 'slug_example'; // string | LinkedIn URL slug (universal_name), e.g. `microsoft`

try {
    $result = $apiInstance->linkedinCompaniesSlugGet($slug);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinCompaniesSlugGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**| LinkedIn URL slug (universal_name), e.g. &#x60;microsoft&#x60; | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugGet200Response**](../Model/LinkedinCompaniesSlugGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinCompaniesSlugJobCountGet()`

```php
linkedinCompaniesSlugJobCountGet($slug): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugJobCountGet200Response
```

Get the number of active jobs at a LinkedIn company

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$slug = 'slug_example'; // string

try {
    $result = $apiInstance->linkedinCompaniesSlugJobCountGet($slug);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinCompaniesSlugJobCountGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugJobCountGet200Response**](../Model/LinkedinCompaniesSlugJobCountGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinCompaniesSlugJobsGet()`

```php
linkedinCompaniesSlugJobsGet($slug, $cursor): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugJobsGet200Response
```

List active job postings at a LinkedIn company

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$slug = 'slug_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinCompaniesSlugJobsGet($slug, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinCompaniesSlugJobsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugJobsGet200Response**](../Model/LinkedinCompaniesSlugJobsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinCompaniesSlugMemberInsightsGet()`

```php
linkedinCompaniesSlugMemberInsightsGet($slug): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugMemberInsightsGet200Response
```

Get a LinkedIn company's aggregated member insights

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$slug = 'slug_example'; // string

try {
    $result = $apiInstance->linkedinCompaniesSlugMemberInsightsGet($slug);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinCompaniesSlugMemberInsightsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugMemberInsightsGet200Response**](../Model/LinkedinCompaniesSlugMemberInsightsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinCompaniesSlugPeopleGet()`

```php
linkedinCompaniesSlugPeopleGet($slug, $cursor): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugPeopleGet200Response
```

List employees of a LinkedIn company

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$slug = 'slug_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinCompaniesSlugPeopleGet($slug, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinCompaniesSlugPeopleGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugPeopleGet200Response**](../Model/LinkedinCompaniesSlugPeopleGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinCompaniesSlugPostsGet()`

```php
linkedinCompaniesSlugPostsGet($slug, $cursor): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugPostsGet200Response
```

List posts published by a LinkedIn company page

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$slug = 'slug_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinCompaniesSlugPostsGet($slug, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinCompaniesSlugPostsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugPostsGet200Response**](../Model/LinkedinCompaniesSlugPostsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinGroupsIdGet()`

```php
linkedinGroupsIdGet($id): \Unifapi\\Sdk\Model\LinkedinGroupsIdGet200Response
```

Get a LinkedIn group by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->linkedinGroupsIdGet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinGroupsIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinGroupsIdGet200Response**](../Model/LinkedinGroupsIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinGroupsIdPostsGet()`

```php
linkedinGroupsIdPostsGet($id, $cursor): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugPostsGet200Response
```

List posts in a LinkedIn group

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinGroupsIdPostsGet($id, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinGroupsIdPostsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugPostsGet200Response**](../Model/LinkedinCompaniesSlugPostsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinJobsIdGet()`

```php
linkedinJobsIdGet($id, $include_skills): \Unifapi\\Sdk\Model\LinkedinJobsIdGet200Response
```

Get a LinkedIn job posting by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$include_skills = 'include_skills_example'; // string

try {
    $result = $apiInstance->linkedinJobsIdGet($id, $include_skills);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinJobsIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **include_skills** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinJobsIdGet200Response**](../Model/LinkedinJobsIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinPostsIdCommentsCommentIdRepliesGet()`

```php
linkedinPostsIdCommentsCommentIdRepliesGet($id, $comment_id, $cursor): \Unifapi\\Sdk\Model\LinkedinPostsIdCommentsCommentIdRepliesGet200Response
```

List replies to a LinkedIn comment

`cursor` here is LinkedIn's `previous_replies_token`. On the first page, send no cursor — LinkedIn's source still expects the param, so the gateway passes `-` as the sentinel it documents.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$comment_id = 'comment_id_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinPostsIdCommentsCommentIdRepliesGet($id, $comment_id, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinPostsIdCommentsCommentIdRepliesGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **comment_id** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinPostsIdCommentsCommentIdRepliesGet200Response**](../Model/LinkedinPostsIdCommentsCommentIdRepliesGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinPostsIdCommentsGet()`

```php
linkedinPostsIdCommentsGet($id, $cursor): \Unifapi\\Sdk\Model\LinkedinPostsIdCommentsCommentIdRepliesGet200Response
```

List top-level comments on a LinkedIn post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinPostsIdCommentsGet($id, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinPostsIdCommentsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinPostsIdCommentsCommentIdRepliesGet200Response**](../Model/LinkedinPostsIdCommentsCommentIdRepliesGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinPostsIdGet()`

```php
linkedinPostsIdGet($id): \Unifapi\\Sdk\Model\LinkedinPostsIdGet200Response
```

Get a LinkedIn post by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->linkedinPostsIdGet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinPostsIdGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinPostsIdGet200Response**](../Model/LinkedinPostsIdGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinPostsIdReactionsGet()`

```php
linkedinPostsIdReactionsGet($id, $cursor, $type): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugPeopleGet200Response
```

List users who reacted to a LinkedIn post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$cursor = 'cursor_example'; // string
$type = 'all'; // string | Filter by reaction type. `all` returns every reaction (default).

try {
    $result = $apiInstance->linkedinPostsIdReactionsGet($id, $cursor, $type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinPostsIdReactionsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **cursor** | **string**|  | [optional] |
| **type** | **string**| Filter by reaction type. &#x60;all&#x60; returns every reaction (default). | [optional] [default to &#39;all&#39;] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugPeopleGet200Response**](../Model/LinkedinCompaniesSlugPeopleGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinPostsIdRepostsGet()`

```php
linkedinPostsIdRepostsGet($id, $cursor): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugPostsGet200Response
```

List reposts of a LinkedIn post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinPostsIdRepostsGet($id, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinPostsIdRepostsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugPostsGet200Response**](../Model/LinkedinCompaniesSlugPostsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinSearchAdsGet()`

```php
linkedinSearchAdsGet($cursor, $keyword, $advertiser_name, $country, $date): \Unifapi\\Sdk\Model\LinkedinSearchAdsGet200Response
```

Search the LinkedIn Ad Library

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cursor = 'cursor_example'; // string
$keyword = 'keyword_example'; // string
$advertiser_name = 'advertiser_name_example'; // string
$country = 'country_example'; // string | ISO-3166-1 alpha-2 code, e.g. `US`
$date = 'date_example'; // string

try {
    $result = $apiInstance->linkedinSearchAdsGet($cursor, $keyword, $advertiser_name, $country, $date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinSearchAdsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cursor** | **string**|  | [optional] |
| **keyword** | **string**|  | [optional] |
| **advertiser_name** | **string**|  | [optional] |
| **country** | **string**| ISO-3166-1 alpha-2 code, e.g. &#x60;US&#x60; | [optional] |
| **date** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinSearchAdsGet200Response**](../Model/LinkedinSearchAdsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinSearchIndustriesGet()`

```php
linkedinSearchIndustriesGet($keyword): \Unifapi\\Sdk\Model\LinkedinSearchIndustriesGet200Response
```

Resolve a free-text industry name to LinkedIn industry IDs

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword = 'keyword_example'; // string

try {
    $result = $apiInstance->linkedinSearchIndustriesGet($keyword);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinSearchIndustriesGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinSearchIndustriesGet200Response**](../Model/LinkedinSearchIndustriesGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinSearchJobsGet()`

```php
linkedinSearchJobsGet($keyword, $cursor, $sort_by, $date_posted, $geocode, $company, $experience_level, $remote, $job_type, $easy_apply, $has_verifications, $under_10_applicants, $fair_chance_employer): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugJobsGet200Response
```

Search LinkedIn jobs by keyword and filters

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword = 'keyword_example'; // string | Free-text search query
$cursor = 'cursor_example'; // string
$sort_by = 'sort_by_example'; // string
$date_posted = 'date_posted_example'; // string
$geocode = 'geocode_example'; // string
$company = 'company_example'; // string
$experience_level = 'experience_level_example'; // string
$remote = 'remote_example'; // string
$job_type = 'job_type_example'; // string
$easy_apply = 'easy_apply_example'; // string
$has_verifications = 'has_verifications_example'; // string
$under_10_applicants = 'under_10_applicants_example'; // string
$fair_chance_employer = 'fair_chance_employer_example'; // string

try {
    $result = $apiInstance->linkedinSearchJobsGet($keyword, $cursor, $sort_by, $date_posted, $geocode, $company, $experience_level, $remote, $job_type, $easy_apply, $has_verifications, $under_10_applicants, $fair_chance_employer);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinSearchJobsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**| Free-text search query | |
| **cursor** | **string**|  | [optional] |
| **sort_by** | **string**|  | [optional] |
| **date_posted** | **string**|  | [optional] |
| **geocode** | **string**|  | [optional] |
| **company** | **string**|  | [optional] |
| **experience_level** | **string**|  | [optional] |
| **remote** | **string**|  | [optional] |
| **job_type** | **string**|  | [optional] |
| **easy_apply** | **string**|  | [optional] |
| **has_verifications** | **string**|  | [optional] |
| **under_10_applicants** | **string**|  | [optional] |
| **fair_chance_employer** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugJobsGet200Response**](../Model/LinkedinCompaniesSlugJobsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinSearchLocationsGet()`

```php
linkedinSearchLocationsGet($keyword): \Unifapi\\Sdk\Model\LinkedinSearchLocationsGet200Response
```

Resolve a free-text location into LinkedIn geocode tokens

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword = 'keyword_example'; // string

try {
    $result = $apiInstance->linkedinSearchLocationsGet($keyword);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinSearchLocationsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinSearchLocationsGet200Response**](../Model/LinkedinSearchLocationsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinSearchPeopleGet()`

```php
linkedinSearchPeopleGet($cursor, $name, $first_name, $last_name, $title, $company, $school, $geocode_location, $current_company, $profile_language, $industry, $service_category): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugPeopleGet200Response
```

Search LinkedIn people by name, title, company, etc.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cursor = 'cursor_example'; // string
$name = 'name_example'; // string
$first_name = 'first_name_example'; // string
$last_name = 'last_name_example'; // string
$title = 'title_example'; // string
$company = 'company_example'; // string
$school = 'school_example'; // string
$geocode_location = 'geocode_location_example'; // string
$current_company = 'current_company_example'; // string
$profile_language = 'profile_language_example'; // string
$industry = 'industry_example'; // string
$service_category = 'service_category_example'; // string

try {
    $result = $apiInstance->linkedinSearchPeopleGet($cursor, $name, $first_name, $last_name, $title, $company, $school, $geocode_location, $current_company, $profile_language, $industry, $service_category);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinSearchPeopleGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cursor** | **string**|  | [optional] |
| **name** | **string**|  | [optional] |
| **first_name** | **string**|  | [optional] |
| **last_name** | **string**|  | [optional] |
| **title** | **string**|  | [optional] |
| **company** | **string**|  | [optional] |
| **school** | **string**|  | [optional] |
| **geocode_location** | **string**|  | [optional] |
| **current_company** | **string**|  | [optional] |
| **profile_language** | **string**|  | [optional] |
| **industry** | **string**|  | [optional] |
| **service_category** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugPeopleGet200Response**](../Model/LinkedinCompaniesSlugPeopleGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinSearchPostsGet()`

```php
linkedinSearchPostsGet($keyword, $cursor, $date_posted, $sort_by, $from_member, $from_company, $content_type): \Unifapi\\Sdk\Model\LinkedinSearchPostsGet200Response
```

Search LinkedIn posts by keyword

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword = 'keyword_example'; // string
$cursor = 'cursor_example'; // string
$date_posted = 'date_posted_example'; // string
$sort_by = 'sort_by_example'; // string
$from_member = 'from_member_example'; // string
$from_company = 'from_company_example'; // string
$content_type = 'content_type_example'; // string

try {
    $result = $apiInstance->linkedinSearchPostsGet($keyword, $cursor, $date_posted, $sort_by, $from_member, $from_company, $content_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinSearchPostsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**|  | |
| **cursor** | **string**|  | [optional] |
| **date_posted** | **string**|  | [optional] |
| **sort_by** | **string**|  | [optional] |
| **from_member** | **string**|  | [optional] |
| **from_company** | **string**|  | [optional] |
| **content_type** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinSearchPostsGet200Response**](../Model/LinkedinSearchPostsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinSearchSchoolsGet()`

```php
linkedinSearchSchoolsGet($keyword, $cursor): \Unifapi\\Sdk\Model\LinkedinSearchSchoolsGet200Response
```

Search LinkedIn schools by keyword

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword = 'keyword_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinSearchSchoolsGet($keyword, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinSearchSchoolsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinSearchSchoolsGet200Response**](../Model/LinkedinSearchSchoolsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameAboutGet()`

```php
linkedinUsersUsernameAboutGet($username): \Unifapi\\Sdk\Model\LinkedinUsersUsernameAboutGet200Response
```

Get a LinkedIn profile's 'about' metadata

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameAboutGet($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameAboutGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameAboutGet200Response**](../Model/LinkedinUsersUsernameAboutGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameCertificationsGet()`

```php
linkedinUsersUsernameCertificationsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameCertificationsGet200Response
```

List a LinkedIn user's certifications

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameCertificationsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameCertificationsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameCertificationsGet200Response**](../Model/LinkedinUsersUsernameCertificationsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameCommentsGet()`

```php
linkedinUsersUsernameCommentsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameCommentsGet200Response
```

List comments authored by a LinkedIn user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameCommentsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameCommentsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameCommentsGet200Response**](../Model/LinkedinUsersUsernameCommentsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameContactGet()`

```php
linkedinUsersUsernameContactGet($username): \Unifapi\\Sdk\Model\LinkedinUsersUsernameContactGet200Response
```

Get a LinkedIn user's public contact info

Returns the contact block (websites, phone numbers, twitter handles, address, wechat) the user has chosen to publish on LinkedIn.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameContactGet($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameContactGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameContactGet200Response**](../Model/LinkedinUsersUsernameContactGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameEducationsGet()`

```php
linkedinUsersUsernameEducationsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameEducationsGet200Response
```

List a LinkedIn user's education

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameEducationsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameEducationsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameEducationsGet200Response**](../Model/LinkedinUsersUsernameEducationsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameExperienceGet()`

```php
linkedinUsersUsernameExperienceGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameExperienceGet200Response
```

List a LinkedIn user's work experience

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameExperienceGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameExperienceGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameExperienceGet200Response**](../Model/LinkedinUsersUsernameExperienceGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameFollowerCountGet()`

```php
linkedinUsersUsernameFollowerCountGet($username): \Unifapi\\Sdk\Model\LinkedinUsersUsernameFollowerCountGet200Response
```

Get a LinkedIn user's follower & connection counts

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameFollowerCountGet($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameFollowerCountGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameFollowerCountGet200Response**](../Model/LinkedinUsersUsernameFollowerCountGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameGet()`

```php
linkedinUsersUsernameGet($username): \Unifapi\\Sdk\Model\LinkedinUsersUsernameGet200Response
```

Get a LinkedIn user profile by URL slug

Returns the canonical LinkedIn profile for the given URL slug (`public_identifier`). Returns 404 not_found if no such user exists.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string | LinkedIn URL slug, e.g. `williamhgates`

try {
    $result = $apiInstance->linkedinUsersUsernameGet($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| LinkedIn URL slug, e.g. &#x60;williamhgates&#x60; | |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameGet200Response**](../Model/LinkedinUsersUsernameGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameHonorsGet()`

```php
linkedinUsersUsernameHonorsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameHonorsGet200Response
```

List a LinkedIn user's honors and awards

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameHonorsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameHonorsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameHonorsGet200Response**](../Model/LinkedinUsersUsernameHonorsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameImagesGet()`

```php
linkedinUsersUsernameImagesGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameImagesGet200Response
```

List image posts authored by a LinkedIn user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameImagesGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameImagesGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameImagesGet200Response**](../Model/LinkedinUsersUsernameImagesGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameInterestsCompaniesGet()`

```php
linkedinUsersUsernameInterestsCompaniesGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameInterestsCompaniesGet200Response
```

List companies a LinkedIn user follows

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameInterestsCompaniesGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameInterestsCompaniesGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameInterestsCompaniesGet200Response**](../Model/LinkedinUsersUsernameInterestsCompaniesGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameInterestsGroupsGet()`

```php
linkedinUsersUsernameInterestsGroupsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameInterestsGroupsGet200Response
```

List LinkedIn groups a user follows

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameInterestsGroupsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameInterestsGroupsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameInterestsGroupsGet200Response**](../Model/LinkedinUsersUsernameInterestsGroupsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernamePostsGet()`

```php
linkedinUsersUsernamePostsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinCompaniesSlugPostsGet200Response
```

List posts authored by a LinkedIn user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernamePostsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernamePostsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinCompaniesSlugPostsGet200Response**](../Model/LinkedinCompaniesSlugPostsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernamePublicationsGet()`

```php
linkedinUsersUsernamePublicationsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernamePublicationsGet200Response
```

List a LinkedIn user's publications

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernamePublicationsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernamePublicationsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernamePublicationsGet200Response**](../Model/LinkedinUsersUsernamePublicationsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameReactionsGet()`

```php
linkedinUsersUsernameReactionsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameReactionsGet200Response
```

List reactions a LinkedIn user has placed on posts

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameReactionsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameReactionsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameReactionsGet200Response**](../Model/LinkedinUsersUsernameReactionsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameRecommendationsGet()`

```php
linkedinUsersUsernameRecommendationsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameRecommendationsGet200Response
```

List recommendations written for a LinkedIn user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameRecommendationsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameRecommendationsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameRecommendationsGet200Response**](../Model/LinkedinUsersUsernameRecommendationsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameSkillsGet()`

```php
linkedinUsersUsernameSkillsGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameSkillsGet200Response
```

List a LinkedIn user's skills

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameSkillsGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameSkillsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameSkillsGet200Response**](../Model/LinkedinUsersUsernameSkillsGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameVideosGet()`

```php
linkedinUsersUsernameVideosGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameVideosGet200Response
```

List video posts authored by a LinkedIn user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameVideosGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameVideosGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameVideosGet200Response**](../Model/LinkedinUsersUsernameVideosGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinUsersUsernameVolunteersGet()`

```php
linkedinUsersUsernameVolunteersGet($username, $cursor): \Unifapi\\Sdk\Model\LinkedinUsersUsernameVolunteersGet200Response
```

List a LinkedIn user's volunteer experience

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\LinkedinApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$username = 'username_example'; // string
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->linkedinUsersUsernameVolunteersGet($username, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinkedinApi->linkedinUsersUsernameVolunteersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**|  | |
| **cursor** | **string**|  | [optional] |

### Return type

[**\Unifapi\\Sdk\Model\LinkedinUsersUsernameVolunteersGet200Response**](../Model/LinkedinUsersUsernameVolunteersGet200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
