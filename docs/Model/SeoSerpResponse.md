# # SeoSerpResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  |
**location** | **string** |  |
**language** | **string** |  |
**device** | **string** |  |
**os** | [**\Unifapi\\Sdk\Model\SeoSerpOs**](SeoSerpOs.md) |  | [optional]
**view** | [**\Unifapi\\Sdk\Model\SeoSerpView**](SeoSerpView.md) |  |
**rank_window** | [**\Unifapi\\Sdk\Model\SeoSerpRankWindow**](SeoSerpRankWindow.md) |  |
**observed_at** | **string** |  | [optional]
**search_url** | **string** |  | [optional]
**total_results** | **int** |  | [optional]
**serp_features** | **string[]** |  |
**summary** | [**\Unifapi\\Sdk\Model\SeoSerpSummary**](SeoSerpSummary.md) |  |
**questions** | [**\Unifapi\\Sdk\Model\SeoSerpQuestion[]**](SeoSerpQuestion.md) | People Also Ask questions useful for SEO content-gap analysis. |
**results** | [**\Unifapi\\Sdk\Model\SeoSerpResult[]**](SeoSerpResult.md) | SERP elements returned in source order. Organic results are billable; ads, reviews, people-also-ask, knowledge graph, and other rich elements are returned as free context. |
**target** | [**\Unifapi\\Sdk\Model\SeoSerpTarget**](SeoSerpTarget.md) |  | [optional]
**competitors** | [**\Unifapi\\Sdk\Model\SeoSerpCompetitor[]**](SeoSerpCompetitor.md) | Organic result domains excluding the optional target domain. Omitted when results are truncated by balance. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
