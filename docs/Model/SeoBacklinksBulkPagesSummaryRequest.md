# # SeoBacklinksBulkPagesSummaryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**targets** | **string[]** | Domains, subdomains, or pages to analyze (up to 1000). Domains/subdomains without https:// and www.; pages as absolute URLs. |
**include_subdomains** | **bool** | Include backlinks pointing to the target&#39;s subdomains. Defaults to true. | [optional]
**rank_scale** | [**\Unifapi\\Sdk\Model\SeoBacklinksRankScale**](SeoBacklinksRankScale.md) |  | [optional]
**view** | [**SeoBacklinksView**](SeoBacklinksView.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
