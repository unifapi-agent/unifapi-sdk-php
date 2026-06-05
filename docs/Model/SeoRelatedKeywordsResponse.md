# # SeoRelatedKeywordsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**seed_keyword** | **string** | Seed keyword echoed from the request. |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SeoKeywordView**](SeoKeywordView.md) |  |
**total_count** | **int** | Total number of related keywords available for the request in DataForSEO&#39;s database. | [optional]
**offset** | **int** | Offset applied to the results. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoRelatedKeywordItem[]**](SeoRelatedKeywordItem.md) | Related keywords with search volume, competition, difficulty, intent, and their own related searches. Each keyword is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
