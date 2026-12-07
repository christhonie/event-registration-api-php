# # EventParticipantCandidateDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  | [optional]
**first_name** | **mixed** |  | [optional]
**last_name** | **mixed** |  |
**email** | **mixed** |  | [optional]
**identity_number** | **mixed** |  | [optional]
**identity_type** | **mixed** |  | [optional]
**identity_country** | **mixed** |  | [optional]
**date_of_birth** | **mixed** |  | [optional]
**gender** | **mixed** |  |
**age** | **mixed** | Age on the first day of the event. | [optional]
**paid** | **mixed** | Retired stored flag. It does not say whether the entry is paid, and it is false for most participants whose entry is paid. An entry is paid when its order line has not been withdrawn and sits on an order whose status is PAID, so read payment state from the participant&#39;s orders. The paid filter on the participant list is answered from the orders, not from this value. Ignored on create and update. | [optional] [readonly]
**confirm_email** | **mixed** |  | [optional]
**active** | **mixed** |  | [optional]
**override_indicator** | **mixed** |  | [optional]
**team_indicator** | **mixed** |  | [optional]
**compliance_status** | **mixed** |  | [optional]
**requires_admin_review** | **mixed** |  | [optional]
**admin_review_reason** | **mixed** |  | [optional]
**day_license_id** | **mixed** | Day-licence id CSA returned on issuance. Null when no licence was issued. Server-owned: ignored on create/update. | [optional] [readonly]
**day_license_issued_at** | **mixed** | When the day licence was issued at CSA. Non-null exactly when a licence was issued. Server-owned: ignored on create/update. | [optional] [readonly]
**day_license_failure** | **mixed** | Why a paid day licence was not issued at CSA; pairs with adminReviewReason DAY_LICENSE_NOT_ISSUED. Server-owned: ignored on create/update. | [optional] [readonly]
**verifying_affiliation_id** | **mixed** | The affiliation that verified the entry&#39;s organisation when the entry was made; null when none did. Server-owned: ignored on create/update. | [optional] [readonly]
**event** | [**\Idealogic\RegistrationAPI\Model\EventDTO**](EventDTO.md) |  |
**series** | [**\Idealogic\RegistrationAPI\Model\SeriesDTO**](SeriesDTO.md) |  | [optional]
**person** | [**\Idealogic\RegistrationAPI\Model\PersonDTO**](PersonDTO.md) |  | [optional]
**category** | [**\Idealogic\RegistrationAPI\Model\EventCategoryDTO**](EventCategoryDTO.md) |  |
**team** | [**\Idealogic\RegistrationAPI\Model\EventParticipantDTO**](EventParticipantDTO.md) | In case this is a team members the participant is linked to the team participant entry. | [optional]
**number** | [**\Idealogic\RegistrationAPI\Model\RaceNumberDTO**](RaceNumberDTO.md) |  | [optional]
**tag** | [**\Idealogic\RegistrationAPI\Model\TagDTO**](TagDTO.md) |  | [optional]
**custom1** | [**\Idealogic\RegistrationAPI\Model\CustomListValueDTO**](CustomListValueDTO.md) |  | [optional]
**custom2** | [**\Idealogic\RegistrationAPI\Model\CustomListValueDTO**](CustomListValueDTO.md) |  | [optional]
**custom3** | [**\Idealogic\RegistrationAPI\Model\CustomListValueDTO**](CustomListValueDTO.md) |  | [optional]
**enrol_instance** | [**\Idealogic\RegistrationAPI\Model\ProcessInstanceDTO**](ProcessInstanceDTO.md) |  | [optional]
**teams** | **mixed** |  | [optional]
**event_race_types** | **mixed** | The race types the participant chose at entry. | [optional]
**orders** | **mixed** |  | [optional]
**races** | **mixed** | The races the participant is in, one entry per start group record, read from their start groups. Read-only: ignored on POST, PUT and PATCH. Empty when the participant holds no start group. | [optional] [readonly]
**members** | **mixed** |  | [optional]
**questions** | **mixed** |  | [optional]
**answer** | **mixed** |  | [optional]
**valid** | **mixed** |  | [optional]
**message** | **mixed** |  | [optional]
**product** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) |  | [optional]
**person_id** | **mixed** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
