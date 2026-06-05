# # BrowserScreenshotRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | Absolute http(s) URL of the page to render. |
**wait_until** | **string** | When navigation is considered complete. &#x60;networkidle0&#x60; waits for the network to go idle (best for JavaScript-heavy pages); &#x60;load&#x60; is fastest. | [optional]
**timeout_ms** | **int** | Navigation timeout in milliseconds (1000–60000). | [optional]
**viewport** | [**\Unifapi\\Sdk\Model\BrowserScreenshotRequestViewport**](BrowserScreenshotRequestViewport.md) |  | [optional]
**full_page** | **bool** | Capture the full scrollable page instead of just the viewport. | [optional]
**format** | **string** | Output image format. | [optional] [default to 'png']
**quality** | **int** | Compression quality (0–100). Only valid for &#x60;jpeg&#x60; and &#x60;webp&#x60;. | [optional]
**selector** | **string** | Capture only the first element matching this CSS selector. | [optional]
**omit_background** | **bool** | Render a transparent background (ignored for &#x60;jpeg&#x60;). | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
