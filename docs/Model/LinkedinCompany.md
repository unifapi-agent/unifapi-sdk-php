# # LinkedinCompany

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | URL slug (LinkedIn&#39;s &#x60;universal_name&#x60;). Use this for every /linkedin/companies/{id}/... endpoint. |
**company_id** | **string** | Numeric LinkedIn-internal id. Exposed because LinkedIn pages and ad-library URLs reference it; not needed for any /linkedin/_* call. |
**name** | **string** |  |
**description** | **string** |  |
**website_url** | **string** |  |
**linkedin_url** | **string** |  |
**is_verified** | **bool** |  |
**is_active** | **bool** |  |
**follower_count** | **int** |  |
**employee_count** | **int** |  |
**employee_count_range** | [**\Unifapi\\Sdk\Model\LinkedinEmployeeCountRange**](LinkedinEmployeeCountRange.md) |  |
**industries** | **string[]** |  |
**specialities** | **string[]** |  |
**headquarters** | [**\Unifapi\\Sdk\Model\LinkedinHeadquarters**](LinkedinHeadquarters.md) |  |
**logo_url** | **string** |  |
**cover_image_url** | **string** |  |
**hashtags** | [**\Unifapi\\Sdk\Model\LinkedinCompanyHashtagsInner[]**](LinkedinCompanyHashtagsInner.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
