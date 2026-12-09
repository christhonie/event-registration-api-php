# # OrganiserSettlementRequestDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **mixed** |  |
**provider_processor_id** | **mixed** |  |
**organiser_id** | **mixed** |  |
**organiser_processor_id** | **mixed** |  | [optional]
**amount** | **mixed** |  |
**settlement_date** | **mixed** |  |
**bank_reference** | **mixed** |  | [optional]
**event_ids** | **mixed** |  | [optional]
**advance** | **mixed** |  | [optional]
**note** | **mixed** |  | [optional]
**invoice_numbers** | **mixed** |  | [optional]
**category** | **mixed** | A payment on the organiser&#39;s behalf (ON_BEHALF): the expense category it falls under in the organiser&#39;s books. Required for ON_BEHALF, refused as error.onbehalfcategory without one; ignored for the other kinds. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
