# # SeoRankedKeywordsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Target domain or page echoed from the request. |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SeoKeywordView**](SeoKeywordView.md) |  |
**total_count** | **int** | Total number of keywords the target ranks for in DataForSEO&#39;s database. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoRankedKeywordItem[]**](SeoRankedKeywordItem.md) | Keywords the target ranks for, each with keyword metrics and the ranking position/URL. Each keyword is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
