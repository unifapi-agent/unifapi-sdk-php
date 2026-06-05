# # GeoMentionsSearchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | [**\Unifapi\\Sdk\Model\GeoMentionsTarget[]**](GeoMentionsTarget.md) | Up to 10 target entities, each a domain or a keyword. |
**engine** | [**GeoEngine**](GeoEngine.md) |  | [optional]
**location** | [**\Unifapi\\Sdk\Model\GeoKeywordSearchVolumeRequestLocation**](GeoKeywordSearchVolumeRequestLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**filters** | [**\Unifapi\\Sdk\Model\GeoMentionsSearchRequestFilters**](GeoMentionsSearchRequestFilters.md) |  | [optional]
**order_by** | [**\Unifapi\\Sdk\Model\DataForSeoOrderByRule[]**](DataForSeoOrderByRule.md) | Sort the matched mentions. Each rule is {\&quot;field\&quot;,\&quot;dir\&quot;} with dir asc or desc; up to 3 rules, applied in order. Sortable fields: ai_search_volume, platform, model. | [optional]
**limit** | **int** | Max mentions to return. Default 100. | [optional]
**offset** | **int** | Mentions to skip. Use cursor beyond 9000. | [optional]
**cursor** | **string** | search_after_token from a previous response, for deep pagination. | [optional]
**view** | [**\Unifapi\\Sdk\Model\GeoView**](GeoView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
