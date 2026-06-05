# # GeoMentionsAggregatedMetricsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | [**\Unifapi\\Sdk\Model\GeoMentionsTarget[]**](GeoMentionsTarget.md) | Up to 10 target entities, each a domain or a keyword. |
**engine** | [**GeoEngine**](GeoEngine.md) |  | [optional]
**location** | [**\Unifapi\\Sdk\Model\GeoKeywordSearchVolumeRequestLocation**](GeoKeywordSearchVolumeRequestLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**filters** | [**\Unifapi\\Sdk\Model\GeoMentionsAggregatedMetricsRequestFilters**](GeoMentionsAggregatedMetricsRequestFilters.md) |  | [optional]
**internal_list_limit** | **int** | Max elements per internal grouped array (source/search-result domains). Default 10. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
