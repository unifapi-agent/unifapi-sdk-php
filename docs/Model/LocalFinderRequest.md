# # LocalFinderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** | Search query to inspect. |
**location** | [**\Unifapi\\Sdk\Model\SerpListLocation**](SerpListLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**limit** | **int** | Number of results to return, matching the limit parameter used across other UnifAPI endpoints. Maps to result depth. | [optional]
**view** | [**SerpListView**](SerpListView.md) |  | [optional]
**device** | [**\Unifapi\\Sdk\Model\SerpListDevice**](SerpListDevice.md) |  | [optional]
**os** | [**\Unifapi\\Sdk\Model\SerpListOs**](SerpListOs.md) |  | [optional]
**min_rating** | **float** | Filter results to places with at least this average rating. | [optional]
**time_filter** | **string** | Filter results by open hours. open_now keeps only places open at request time. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
