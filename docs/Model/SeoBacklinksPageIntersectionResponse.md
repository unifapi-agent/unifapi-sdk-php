# # SeoBacklinksPageIntersectionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**targets** | **string[]** | The requested targets, in request order, echoed back. Each links_to entry&#39;s target matches one of these. |
**view** | [**\Unifapi\\Sdk\Model\SeoBacklinksView**](SeoBacklinksView.md) |  |
**total_count** | **int** | Total number of intersecting pages available in DataForSEO&#39;s database. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoBacklinksPageIntersectionItem[]**](SeoBacklinksPageIntersectionItem.md) | Referring pages that link to the requested targets, with the backlinks to each target. Each page is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
