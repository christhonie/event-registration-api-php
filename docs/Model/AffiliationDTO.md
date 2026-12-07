# # AffiliationDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  |
**organisation_id** | **mixed** |  |
**organisation_name** | **mixed** |  |
**period** | [**\Idealogic\RegistrationAPI\Model\AffiliatePeriodSummaryDTO**](AffiliatePeriodSummaryDTO.md) |  |
**status** | **mixed** |  |
**valid_from** | **mixed** | Set when the affiliation is completed. Absent on a draft. | [optional]
**valid_to** | **mixed** |  | [optional]
**criteria** | **mixed** |  | [optional]
**amount_billed** | **mixed** |  | [optional]
**process_id** | **mixed** | The run of the form that holds the draft, to resume it. | [optional]
**order_id** | **mixed** | The order to act on: the one that awaits payment where there is one, else the affiliation&#39;s latest order. An affiliation usually has one order and may have several. | [optional]
**order_number** | **mixed** |  | [optional]
**order_status** | **mixed** |  | [optional]
**payment_url** | **mixed** | Where that order is paid. Present only while the affiliation awaits payment. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
