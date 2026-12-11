# # Registration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**findings** | **mixed** | The area&#39;s errors and warnings, in the order the checks reported them; empty when there are none. | [optional]
**channel** | **mixed** | SYSTEM: a registration process; EXTERNAL: an external link; NONE: neither. | [optional]
**process_name** | **mixed** | The registration process&#39;s name, for SYSTEM. | [optional]
**membership_required** | **mixed** | CSA membership is checked: the event&#39;s setting, else its series&#39;. | [optional]
**licence_required** | **mixed** | A CSA licence is checked: the event&#39;s setting, else its series&#39;. | [optional]
**proof_later_allowed** | **mixed** | A participant without proof may enter and show it later (the event is not strict). | [optional]
**day_licence_allowed** | **mixed** | A participant without a licence may buy a day licence. | [optional]
**team_entry** | **mixed** | The event takes team entries (E15 Team entry): its switch, whatever way entries are taken. | [optional]
**team_list_slot** | **mixed** | The custom list, 1, 2 or 3, that holds the team names; absent when none is chosen. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
