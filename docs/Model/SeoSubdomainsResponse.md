# # SeoSubdomainsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Target domain echoed from the request. |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SeoDomainMetricsView**](SeoDomainMetricsView.md) |  |
**total_count** | **int** | Total number of subdomains available for the target. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoSubdomainItem[]**](SeoSubdomainItem.md) | Subdomains of the target with ranking and traffic metrics. Each subdomain is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
