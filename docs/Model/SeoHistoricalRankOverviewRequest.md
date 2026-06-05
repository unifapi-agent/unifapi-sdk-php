# # SeoHistoricalRankOverviewRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Target domain, such as example.com or https://example.com. Specified without www. |
**location** | [**\Unifapi\\Sdk\Model\SeoHistoricalRankOverviewLocation**](SeoHistoricalRankOverviewLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**date_from** | **string** | Start of the history window. Date in yyyy-mm-dd format. Minimum date: 2019-01-01. | [optional]
**date_to** | **string** | End of the history window. Date in yyyy-mm-dd format. Minimum date: 2019-01-01. | [optional]
**view** | [**SeoDomainMetricsView**](SeoDomainMetricsView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
