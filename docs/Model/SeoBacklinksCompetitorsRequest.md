# # SeoBacklinksCompetitorsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Domain, subdomain, or page to analyze. A domain or subdomain is specified without https:// and www. (example.com); a page is specified as an absolute URL (https://example.com/blog/). |
**main_domain** | **bool** | Treat the target and competitors as root domains rather than exact subdomains. | [optional]
**exclude_large_domains** | **bool** | Exclude very large generic domains (e.g. youtube.com, facebook.com) from results. | [optional]
**exclude_internal_backlinks** | **bool** | Exclude internal backlinks from the target&#39;s own subdomains. Defaults to true. | [optional]
**rank_scale** | [**\Unifapi\\Sdk\Model\SeoBacklinksRankScale**](SeoBacklinksRankScale.md) |  | [optional]
**filters** | [**\Unifapi\\Sdk\Model\SeoBacklinksCompetitorsRequestFilters**](SeoBacklinksCompetitorsRequestFilters.md) |  | [optional]
**order_by** | [**\Unifapi\\Sdk\Model\DataForSeoOrderByRule[]**](DataForSeoOrderByRule.md) | Sort the returned competitors. Each rule is {\&quot;field\&quot;,\&quot;dir\&quot;} with dir asc or desc; up to 3 rules, applied in order. Sortable fields: rank, intersections. | [optional]
**limit** | **int** | Maximum number of records to return. Defaults to 100. | [optional]
**offset** | **int** | Number of records to skip from the start of the results. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
