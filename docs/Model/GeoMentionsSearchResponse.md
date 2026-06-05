# # GeoMentionsSearchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**engine** | [**\Unifapi\\Sdk\Model\GeoEngine**](GeoEngine.md) |  |
**location** | **string** |  |
**language** | **string** |  |
**total_count** | **int** | Total mentions matching the request. | [optional]
**returned_count** | **int** | Mentions returned in results. |
**cursor** | **string** | search_after_token for the next page, when more remain. | [optional]
**results** | [**\Unifapi\\Sdk\Model\GeoMentionRecord[]**](GeoMentionRecord.md) | One billable record per matched mention. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
