# # Error

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | Closed vocabulary - see docs/adr/0003-error-model.md. |
**message** | **string** |  |
**request_id** | **string** | UnifAPI request id, e.g. &#x60;unif_&lt;id&gt;&#x60;. Source ids are not exposed. | [optional]
**issues** | **mixed[]** | Present only when type&#x3D;validation_error. | [optional]
**billing** | [**\Unifapi\\Sdk\Model\ErrorBilling**](ErrorBilling.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
