# # SeoBacklinksDomainPageItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | Page URL on the target that receives backlinks. |
**domain** | **string** | Domain that hosts the page. | [optional]
**ip** | **string** | IP address the page is served from. | [optional]
**status_code** | **int** | Last HTTP status code seen for the page. | [optional]
**first_visited** | **string** | Date DataForSEO first crawled the page. | [optional]
**fetch_time** | **string** | Date the page was last crawled. | [optional]
**size** | **int** | Page size in bytes. | [optional]
**media_type** | **string** | Media type of the page, e.g. text/html. | [optional]
**title** | **string** | Title of the page, if available. | [optional]
**rank** | **int** | Backlink rank of the target, similar to PageRank (0-1000 by default). | [optional]
**backlinks** | **int** | Number of backlinks pointing to the target. | [optional]
**backlinks_spam_score** | **int** | Average spam score of the referring pages, 0-100. | [optional]
**first_seen** | **string** | Date DataForSEO first found a backlink for the target. | [optional]
**lost_date** | **string** | Date the last backlink was lost, if the target currently has none. | [optional]
**broken_backlinks** | **int** | Number of backlinks pointing to broken (4xx/5xx) pages of the target. | [optional]
**broken_pages** | **int** | Number of broken target pages that still receive backlinks. | [optional]
**referring_domains** | **int** | Number of referring domains pointing to the target. | [optional]
**referring_main_domains** | **int** | Number of referring root domains pointing to the target. | [optional]
**referring_pages** | **int** | Number of referring pages pointing to the target. | [optional]
**referring_ips** | **int** | Number of referring IP addresses pointing to the target. | [optional]
**referring_subnets** | **int** | Number of referring subnets pointing to the target. | [optional]
**referring_domains_nofollow** | **int** | Referring domains linking only with nofollow backlinks (full view). | [optional]
**referring_main_domains_nofollow** | **int** | Referring root domains linking only with nofollow backlinks (full view). | [optional]
**referring_pages_nofollow** | **int** | Referring pages linking only with nofollow backlinks (full view). | [optional]
**referring_links_tld** | **array<string,int>** | Referring links grouped by top-level domain of the referring page (full view). | [optional]
**referring_links_types** | **array<string,int>** | Referring links grouped by link type, e.g. anchor, image, redirect (full view). | [optional]
**referring_links_attributes** | **array<string,int>** | Referring links grouped by link attribute, e.g. nofollow, sponsored, ugc (full view). | [optional]
**referring_links_platform_types** | **array<string,int>** | Referring links grouped by platform type, e.g. cms, blogs, ecommerce (full view). | [optional]
**referring_links_semantic_locations** | **array<string,int>** | Referring links grouped by semantic location on the page, e.g. article, footer (full view). | [optional]
**referring_links_countries** | **array<string,int>** | Referring links grouped by country of the referring page (full view). | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
