# # SeoReferringDomainsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Target echoed from the request. |
**view** | [**\Unifapi\\Sdk\Model\SeoBacklinksView**](SeoBacklinksView.md) |  |
**total_count** | **int** | Total number of referring domains available in DataForSEO&#39;s database. | [optional]
**results** | [**\Unifapi\\Sdk\Model\SeoReferringDomainItem[]**](SeoReferringDomainItem.md) | Referring domains pointing to the target, with backlink counters. Each domain is one billable record. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
