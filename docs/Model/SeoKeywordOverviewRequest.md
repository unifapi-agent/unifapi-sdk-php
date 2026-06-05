# # SeoKeywordOverviewRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **string[]** | Keywords to look up (1-700). Returns current metrics for each keyword. |
**location** | [**\Unifapi\\Sdk\Model\SeoKeywordOverviewLocation**](SeoKeywordOverviewLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**include_serp_info** | **bool** | When true, include SERP data (result count and SERP feature types) for each keyword. Can add source cost. | [optional]
**view** | [**SeoKeywordView**](SeoKeywordView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
