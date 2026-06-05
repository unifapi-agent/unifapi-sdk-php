# # LocalFinderResponse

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
**results** | [**\Unifapi\\Sdk\Model\SerpListElement[]**](SerpListElement.md) | Local Finder places — the expanded local-pack listing. Each place is billable; ads are free context. Phone, rating, and booking details are surfaced when present. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
