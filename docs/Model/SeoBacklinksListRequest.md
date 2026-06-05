# # SeoBacklinksListRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Domain, subdomain, or page to analyze. A domain or subdomain is specified without https:// and www. (example.com); a page is specified as an absolute URL (https://example.com/blog/). |
**mode** | **string** | Result grouping: as_is returns every backlink (default), one_per_domain returns one per referring domain, one_per_anchor returns one per anchor. | [optional]
**backlinks_status_type** | [**\Unifapi\\Sdk\Model\SeoBacklinksStatusType**](SeoBacklinksStatusType.md) |  | [optional]
**include_subdomains** | **bool** | Include backlinks pointing to the target&#39;s subdomains. Defaults to true. | [optional]
**include_indirect_links** | **bool** | Include indirect links (via redirects or canonicals) to the target. Defaults to true. | [optional]
**exclude_internal_backlinks** | **bool** | Exclude internal backlinks from the target&#39;s own subdomains. Defaults to true. | [optional]
**rank_scale** | [**\Unifapi\\Sdk\Model\SeoBacklinksRankScale**](SeoBacklinksRankScale.md) |  | [optional]
**filters** | [**\Unifapi\\Sdk\Model\SeoBacklinksListRequestFilters**](SeoBacklinksListRequestFilters.md) |  | [optional]
**order_by** | [**\Unifapi\\Sdk\Model\DataForSeoOrderByRule[]**](DataForSeoOrderByRule.md) | Sort the returned backlinks. Each rule is {\&quot;field\&quot;,\&quot;dir\&quot;} with dir asc or desc; up to 3 rules, applied in order. Sortable fields: domain_from, url_from, url_to, domain_to, dofollow, is_new, is_lost, is_broken, rank, page_from_rank, domain_from_rank, backlink_spam_score, item_type, anchor, tld_from, semantic_location, first_seen, last_seen. | [optional]
**limit** | **int** | Maximum number of records to return. Defaults to 100. | [optional]
**offset** | **int** | Number of records to skip from the start of the results. | [optional]
**search_after_token** | **string** | Continuation token from a previous response, used to page past the 20,000-result offset limit. Keep all other parameters identical when paging. | [optional]
**view** | [**SeoBacklinksView**](SeoBacklinksView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
