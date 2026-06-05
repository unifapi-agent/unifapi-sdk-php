# # HotelInfoRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hotel_identifier** | **string** | Unique hotel id returned by /hotels/search. |
**location** | [**\Unifapi\\Sdk\Model\HotelInfoLocation**](HotelInfoLocation.md) |  | [optional]
**language** | **string** | Search language as an ISO code or full language name. Defaults to en. | [optional]
**check_in** | **string** | Check-in date. Date in YYYY-MM-DD format. | [optional]
**check_out** | **string** | Check-out date. Date in YYYY-MM-DD format. | [optional]
**currency** | **string** | ISO 4217 currency code for prices, such as USD. | [optional]
**adults** | **int** | Number of adult guests. | [optional]
**children** | **int[]** | Ages of children staying, used to refine availability and pricing. | [optional]
**load_prices_by_dates** | **bool** | When true, return a daily price calendar across the requested date range instead of a single stay price. | [optional]
**prices_start_date** | **string** | Start date for the daily price calendar. Date in YYYY-MM-DD format. | [optional]
**prices_end_date** | **string** | End date for the daily price calendar. Date in YYYY-MM-DD format. | [optional]
**prices_date_range** | **string** | Predefined period for the daily price calendar, such as next_30_days. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
