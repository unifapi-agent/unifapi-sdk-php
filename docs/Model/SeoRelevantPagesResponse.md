# # SeoRelevantPagesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Target domain echoed from the request. |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SeoDomainMetricsView**](SeoDomainMetricsView.md) |  |
**total_count** | **int** | Total number of ranking pages available for the target. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoRelevantPageItem[]**](SeoRelevantPageItem.md) | Pages of the target ranked by traffic, each with ranking metrics. Each page is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
