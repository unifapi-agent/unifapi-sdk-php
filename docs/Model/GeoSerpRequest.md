# # GeoSerpRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** | Search query to inspect in AI Mode. |
**target** | **string** | Optional domain or URL to mark when it appears in AI Mode answers, links, or cited references. | [optional]
**location** | [**\Unifapi\\Sdk\Model\GeoSerpLocation**](GeoSerpLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**device** | **string** | AI SERP device type. Defaults to desktop. | [optional]
**include_pixel_rankings** | **bool** | When true, request pixel rectangle data for visual AI SERP analysis. | [optional]
**view** | [**GeoSerpView**](GeoSerpView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
