# # SeoCompetitorsDomainResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Target domain echoed from the request. |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SeoDomainMetricsView**](SeoDomainMetricsView.md) |  |
**total_count** | **int** | Total number of competing domains available in DataForSEO&#39;s database. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoCompetitorDomainItem[]**](SeoCompetitorDomainItem.md) | Domains competing with the target, with shared-keyword counts and traffic metrics. Each domain is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
