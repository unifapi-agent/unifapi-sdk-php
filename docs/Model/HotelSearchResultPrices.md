# # HotelSearchResultPrices

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**price** | **float** | Nightly price in the response currency. | [optional]
**price_without_discount** | **float** | Full nightly price before any discount, when a discount applies. | [optional]
**currency** | **string** | ISO 4217 currency code for the price, such as USD. | [optional]
**discount_text** | **string** | Discount label, such as \&quot;23% less than usual\&quot;. | [optional]
**prices_by_dates** | [**\Unifapi\\Sdk\Model\HotelPriceByDate[]**](HotelPriceByDate.md) | Daily price calendar, populated when /hotels/info requests load_prices_by_dates. | [optional]
**extras** | **array** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
