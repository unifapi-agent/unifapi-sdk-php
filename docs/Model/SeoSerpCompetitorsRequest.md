# # SeoSerpCompetitorsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **string[]** | Seed keywords (1-200). Returns the domains that rank for them. |
**location** | [**\Unifapi\\Sdk\Model\SeoSerpCompetitorsLocation**](SeoSerpCompetitorsLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**include_subdomains** | **bool** | When true (default), count subdomain rankings toward each domain. | [optional]
**limit** | **int** | Maximum number of competing domains to return. Defaults to 100. | [optional]
**offset** | **int** | Number of domains to skip from the start of the results. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
