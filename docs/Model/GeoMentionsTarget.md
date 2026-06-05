# # GeoMentionsTarget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** | Target domain (no protocol/www). Provide domain or keyword. | [optional]
**keyword** | **string** | Target keyword. Provide domain or keyword. | [optional]
**filter** | **string** | Whether to include or exclude matches for this entity. Defaults to include. | [optional]
**scope** | **string[]** | Where to look. Domain scopes: any, sources, search_results. Keyword scopes: any, question, answer, brand_entities, fan_out_queries. | [optional]
**match** | **string** | Keyword match type. word &#x3D; full-term match; partial &#x3D; substring. Defaults to word. | [optional]
**include_subdomains** | **bool** | Include subdomains of the target domain. Defaults to false. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
