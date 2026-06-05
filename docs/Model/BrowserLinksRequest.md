# # BrowserLinksRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | Absolute http(s) URL of the page to render. |
**wait_until** | **string** | When navigation is considered complete. &#x60;networkidle0&#x60; waits for the network to go idle (best for JavaScript-heavy pages); &#x60;load&#x60; is fastest. | [optional]
**timeout_ms** | **int** | Navigation timeout in milliseconds (1000–60000). | [optional]
**visible_links_only** | **bool** | Only return links visible in the rendered viewport. | [optional]
**exclude_external_links** | **bool** | Drop links that point to a different domain than the page. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
