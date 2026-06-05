# # GeoSerpResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  |
**location** | **string** |  |
**language** | **string** |  |
**device** | **string** |  |
**surface** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\GeoSerpView**](GeoSerpView.md) |  |
**observed_at** | **string** |  | [optional]
**search_url** | **string** |  | [optional]
**total_results** | **int** |  | [optional]
**serp_features** | **string[]** |  |
**results** | [**\Unifapi\\Sdk\Model\GeoSerpResult[]**](GeoSerpResult.md) | AI SERP elements returned in source order. Top-level AI overview records are billable; cited references, links, images, and answer sections are returned as context inside each result. |
**target** | [**\Unifapi\\Sdk\Model\GeoSerpTarget**](GeoSerpTarget.md) |  | [optional]
**competitors** | [**\Unifapi\\Sdk\Model\GeoSerpCompetitor[]**](GeoSerpCompetitor.md) | Domains cited or linked by AI Mode, excluding the optional target domain. Omitted when results are truncated by balance. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
