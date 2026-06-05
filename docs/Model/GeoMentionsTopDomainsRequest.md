# # GeoMentionsTopDomainsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | [**\Unifapi\\Sdk\Model\GeoMentionsTarget[]**](GeoMentionsTarget.md) | Up to 10 target entities, each a domain or a keyword. |
**engine** | [**GeoEngine**](GeoEngine.md) |  | [optional]
**location** | [**\Unifapi\\Sdk\Model\GeoKeywordSearchVolumeRequestLocation**](GeoKeywordSearchVolumeRequestLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**links_scope** | **string** | Which links to extract domains from. Defaults to sources. | [optional]
**filters** | [**\Unifapi\\Sdk\Model\GeoMentionsAggregatedMetricsRequestFilters**](GeoMentionsAggregatedMetricsRequestFilters.md) |  | [optional]
**items_list_limit** | **int** | Max number of top domains to return. Default 5. | [optional]
**internal_list_limit** | **int** | Max elements per internal grouped array. Default 5. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
