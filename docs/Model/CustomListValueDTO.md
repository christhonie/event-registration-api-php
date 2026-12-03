# # CustomListValueDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** | A unique name for the list entry. |
**code** | **mixed** | Optional code to identity the entry. Could also be used as a filter, if required. | [optional]
**excluded** | **mixed** | The value is not a competing entity and is dropped from any leaderboard grouped by this list, e.g. &#39;Home School&#39;. | [optional]
**list** | [**\Idealogic\RegistrationAPI\Model\CustomListDTO**](CustomListDTO.md) |  |
**organisation** | [**\Idealogic\RegistrationAPI\Model\OrganisationDTO**](OrganisationDTO.md) | The organisation the value stands for; absent for a value that is not an organisation, such as Home School. Set by the system when an organisation is registered or seeded. Server-owned: ignored on create/update. Read back with its id and name. | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
