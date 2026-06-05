# # SeoBacklinksDomainIntersectionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**targets** | **string[]** | Domains, subdomains, or pages to find common referring domains for (1-20). Order is preserved as the 1-based index in the response. |
**exclude_targets** | **string[]** | Domains, subdomains, or pages to exclude (up to 10). Domains linking to these are dropped. | [optional]
**intersection_mode** | **string** | all (default) returns domains linking to any target; partial returns only domains linking to every target. | [optional]
**backlinks_status_type** | [**\Unifapi\\Sdk\Model\SeoBacklinksStatusType**](SeoBacklinksStatusType.md) |  | [optional]
**include_subdomains** | **bool** | Include backlinks pointing to the target&#39;s subdomains. Defaults to true. | [optional]
**include_indirect_links** | **bool** | Include indirect links (via redirects or canonicals) to the target. Defaults to true. | [optional]
**exclude_internal_backlinks** | **bool** | Exclude internal backlinks from the target&#39;s own subdomains. Defaults to true. | [optional]
**internal_list_limit** | **int** | Maximum number of entries kept in each referring_links_* breakdown map. Defaults to 10. | [optional]
**rank_scale** | [**\Unifapi\\Sdk\Model\SeoBacklinksRankScale**](SeoBacklinksRankScale.md) |  | [optional]
**filters** | [**\Unifapi\\Sdk\Model\SeoBacklinksDomainIntersectionRequestFilters**](SeoBacklinksDomainIntersectionRequestFilters.md) |  | [optional]
**backlinks_filters** | [**\Unifapi\\Sdk\Model\SeoBacklinksAnchorsRequestBacklinksFilters**](SeoBacklinksAnchorsRequestBacklinksFilters.md) |  | [optional]
**order_by** | [**\Unifapi\\Sdk\Model\DataForSeoOrderByRule[]**](DataForSeoOrderByRule.md) | Sort the intersecting domains. Prefix each field with the 1-based target index, e.g. 1.rank. Each rule is {\&quot;field\&quot;,\&quot;dir\&quot;} with dir asc or desc; up to 3 rules, applied in order. Sortable fields: rank, backlinks, backlinks_spam_score, referring_domains, referring_main_domains, referring_pages, referring_ips, referring_subnets, broken_backlinks, broken_pages, first_seen, lost_date. | [optional]
**limit** | **int** | Maximum number of records to return. Defaults to 100. | [optional]
**offset** | **int** | Number of records to skip from the start of the results. | [optional]
**view** | [**SeoBacklinksView**](SeoBacklinksView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
