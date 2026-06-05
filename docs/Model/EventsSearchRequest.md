# # EventsSearchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** | Search query to inspect. |
**location** | [**\Unifapi\\Sdk\Model\SerpListLocation**](SerpListLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**limit** | **int** | Number of results to return, matching the limit parameter used across other UnifAPI endpoints. Maps to result depth. | [optional]
**view** | [**SerpListView**](SerpListView.md) |  | [optional]
**os** | [**\Unifapi\\Sdk\Model\SerpListOs**](SerpListOs.md) |  | [optional]
**date_range** | **string** | Restrict events to a relative date range. Defaults to all upcoming events. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
