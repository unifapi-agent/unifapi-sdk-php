# # EventsSearchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  |
**location** | **string** |  |
**language** | **string** |  |
**view** | [**\Unifapi\\Sdk\Model\SerpListView**](SerpListView.md) |  |
**observed_at** | **string** |  | [optional]
**search_url** | **string** |  | [optional]
**item_types** | **string[]** | SERP element types present in the result, in source order. |
**total_results** | **int** |  | [optional]
**result_count** | **int** | Number of result elements returned. |
**results** | [**\Unifapi\\Sdk\Model\SerpListElement[]**](SerpListElement.md) | Individual events results flattened from the events block. Each event is one billable record; date, venue, and ticket details are carried in extras. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
