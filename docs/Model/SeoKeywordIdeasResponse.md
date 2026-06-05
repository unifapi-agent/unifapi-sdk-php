# # SeoKeywordIdeasResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**seed_keywords** | **string[]** | Seed keywords echoed from the request. |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SeoKeywordView**](SeoKeywordView.md) |  |
**total_count** | **int** | Total number of keyword ideas available for the request in DataForSEO&#39;s database. | [optional]
**offset** | **int** | Offset applied to the results. | [optional]
**offset_token** | **string** | Pass this token as offset_token to fetch the next page of ideas. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoKeywordItem[]**](SeoKeywordItem.md) | Keyword ideas with search volume, competition, difficulty, and intent. Each keyword is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
