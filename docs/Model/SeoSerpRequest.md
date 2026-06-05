# # SeoSerpRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** | Search query to inspect. |
**target** | **string** | Optional domain or URL to mark in the results, such as example.com or https://example.com/page. | [optional]
**location** | [**\Unifapi\\Sdk\Model\SeoSerpLocation**](SeoSerpLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**device** | **string** | SERP device type. Defaults to desktop. | [optional]
**os** | [**SeoSerpOs**](SeoSerpOs.md) |  | [optional]
**page** | **int** | 1-based Google result page to start from. Defaults to 1. Implemented with Google&#39;s start parameter and ranks are adjusted to global SERP positions. | [optional]
**depth** | **int** | Organic result depth to crawl from the requested page. Defaults to 10. DataForSEO bills source in 10-result pages; UnifAPI bills returned billable organic records. | [optional]
**limit** | **int** | Number of organic results to return, matching the limit parameter used across other UnifAPI endpoints. Maps to DataForSEO depth and is used only when depth is omitted; defaults to 10. | [optional]
**view** | [**SeoSerpView**](SeoSerpView.md) |  | [optional]
**include_ai_overview** | **bool** | When true, ask DataForSEO to load asynchronous Google AI Overview blocks in the organic SERP when available. This can add source cost. | [optional]
**people_also_ask_depth** | **int** | Optional click depth for People Also Ask expansion. Useful for SEO content-gap research and can add source cost. | [optional]
**include_pixel_rankings** | **bool** | When true, request pixel rectangle data for above-the-fold and visual rank analysis. This can add source cost. | [optional]
**viewport** | [**\Unifapi\\Sdk\Model\SeoSerpViewport**](SeoSerpViewport.md) |  | [optional]
**google_domain** | **string** | Optional Google domain override such as google.co.uk or google.de. | [optional]
**google_search_params** | **string** | Advanced Google search URL parameters such as nfpr&#x3D;1. Prefer typed fields like page and include_omitted_results when available. | [optional]
**include_omitted_results** | **bool** | When true, adds filter&#x3D;0 to inspect Google results that may otherwise be omitted. Useful for deep rank checks. | [optional]
**remove_url_params** | **string[]** | URL query parameters to remove from result URLs before matching, such as srsltid. | [optional]
**expand_related_results** | **bool** | When true, return related/sitelink-style organic results as separate organic elements instead of nesting them. | [optional]
**stop_at_target** | **bool** | When true and target is provided, stop crawling once the target is found. Useful for cheaper deep-rank checks, but later competitors may be omitted. | [optional]
**target_match** | [**\Unifapi\\Sdk\Model\SeoSerpTargetMatch**](SeoSerpTargetMatch.md) |  | [optional]
**target_search_mode** | [**\Unifapi\\Sdk\Model\SeoSerpTargetSearchMode**](SeoSerpTargetSearchMode.md) |  | [optional]
**target_element_types** | [**\Unifapi\\Sdk\Model\SeoSerpTargetElementType[]**](SeoSerpTargetElementType.md) | SERP element types to inspect for stop_at_target matches. Defaults to all first-level URL/domain elements. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
