# # GeoMentionsCrossAggregatedMetricsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**groups** | [**\Unifapi\\Sdk\Model\GeoMentionsCrossGroup[]**](GeoMentionsCrossGroup.md) | Labeled target groups to compare against each other. |
**engine** | [**GeoEngine**](GeoEngine.md) |  | [optional]
**location** | [**\Unifapi\\Sdk\Model\GeoKeywordSearchVolumeRequestLocation**](GeoKeywordSearchVolumeRequestLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**filters** | [**\Unifapi\\Sdk\Model\GeoMentionsAggregatedMetricsRequestFilters**](GeoMentionsAggregatedMetricsRequestFilters.md) |  | [optional]
**internal_list_limit** | **int** | Max elements per internal grouped array. Default 5. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
