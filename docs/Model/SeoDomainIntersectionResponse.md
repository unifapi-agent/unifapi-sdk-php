# # SeoDomainIntersectionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target1** | **string** | First domain echoed from the request. |
**target2** | **string** | Second domain echoed from the request. |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SeoKeywordView**](SeoKeywordView.md) |  |
**total_count** | **int** | Total number of intersecting keywords available in DataForSEO&#39;s database. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoDomainIntersectionItem[]**](SeoDomainIntersectionItem.md) | Keywords shared by the two domains, with each domain&#39;s ranking position. Each keyword is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
