# # SeoRelatedKeywordItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** | Keyword phrase. |
**search_volume** | **int** | Average monthly Google search volume. | [optional]
**cpc** | **float** | Average cost-per-click in USD. | [optional]
**competition** | **float** | Google Ads competition index between 0 and 1. | [optional]
**competition_level** | **string** | Google Ads competition level: LOW, MEDIUM, or HIGH. | [optional]
**keyword_difficulty** | **int** | Relative difficulty of ranking in the top-10 organic results, 0-100. | [optional]
**search_intent** | **string** | Main search intent: informational, navigational, commercial, or transactional. | [optional]
**search_intent_alternatives** | **string[]** | Supplementary search intents detected for the keyword. | [optional]
**low_top_of_page_bid** | **float** | Lower-range top-of-page bid in USD from Google Ads. | [optional]
**high_top_of_page_bid** | **float** | Upper-range top-of-page bid in USD from Google Ads. | [optional]
**words_count** | **int** | Number of words in the keyword. | [optional]
**detected_language** | **string** | Language detected for the keyword. | [optional]
**search_volume_trend** | [**\Unifapi\\Sdk\Model\SeoKeywordSearchVolumeTrend**](SeoKeywordSearchVolumeTrend.md) |  | [optional]
**serp_item_types** | **string[]** | SERP feature types present for the keyword (only with include_serp_info). | [optional]
**serp_results_count** | **int** | Number of organic results Google reports for the keyword. | [optional]
**monthly_searches** | [**\Unifapi\\Sdk\Model\SeoKeywordMonthlySearch[]**](SeoKeywordMonthlySearch.md) | Per-month search volume for the past 12 months (full view only). | [optional]
**last_updated_at** | **string** | When DataForSEO last refreshed the keyword metrics. | [optional]
**depth** | **int** | Search depth at which this keyword was found, relative to the seed keyword. | [optional]
**related_keywords** | **string[]** | Keywords from the &#39;searches related to&#39; SERP element for this keyword. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
