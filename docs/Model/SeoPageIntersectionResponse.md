# # SeoPageIntersectionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pages** | **string[]** | Page URLs echoed from the request, in order. |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SeoKeywordView**](SeoKeywordView.md) |  |
**total_count** | **int** | Total number of intersecting keywords available in DataForSEO&#39;s database. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoPageIntersectionItem[]**](SeoPageIntersectionItem.md) | Keywords the requested pages rank for, with each page&#39;s ranking position. Each keyword is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
