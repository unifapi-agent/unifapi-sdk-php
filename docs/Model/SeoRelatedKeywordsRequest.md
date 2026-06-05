# # SeoRelatedKeywordsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** | Seed keyword. Returns keywords from Google&#39;s &#39;searches related to&#39; element. |
**location** | [**\Unifapi\\Sdk\Model\SeoRelatedKeywordsLocation**](SeoRelatedKeywordsLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**depth** | **int** | Keyword search depth, 0-4. Higher depth returns more keywords (1≈8, 2≈72, 3≈584, 4≈4680). Defaults to 1. | [optional]
**limit** | **int** | Maximum number of related keywords to return. Defaults to 100. | [optional]
**offset** | **int** | Number of related keywords to skip from the start of the results. | [optional]
**ignore_synonyms** | **bool** | When true, exclude highly similar keywords and return only core keywords. | [optional]
**include_serp_info** | **bool** | When true, include SERP data (result count and SERP feature types) for each keyword. Can add source cost. | [optional]
**include_seed_keyword** | **bool** | When true, include metrics for the seed keyword in the response. | [optional]
**view** | [**SeoKeywordView**](SeoKeywordView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
