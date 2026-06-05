# # SeoBacklinksHistoryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Domain, subdomain, or page to analyze. A domain or subdomain is specified without https:// and www. (example.com); a page is specified as an absolute URL (https://example.com/blog/). |
**date_from** | **string** | Start date (yyyy-mm-dd) for the history. Minimum 2019-01-30; defaults to one year ago. | [optional]
**date_to** | **string** | End date (yyyy-mm-dd). Defaults to today. | [optional]
**rank_scale** | [**\Unifapi\\Sdk\Model\SeoBacklinksRankScale**](SeoBacklinksRankScale.md) |  | [optional]
**view** | [**SeoBacklinksView**](SeoBacklinksView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
