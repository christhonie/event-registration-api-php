# # CustomListDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional]
**name** | **mixed** | A unique name for the list. |
**display_name** | **mixed** | The display name used on-screen or in reports | [optional]
**display_code** | **bool** |  |
**meta_key** | **mixed** | Meta key to associate values from this list to a Person. | [optional]
**organisation** | [**\Idealogic\RegistrationAPI\Model\OrganisationDTO**](OrganisationDTO.md) |  |
**allow_other** | **mixed** | Whether a question on this list offers the choice Other: a choice the list allows, not a value on it. Off by default. A full update that omits it keeps the stored setting. | [optional]
**other_label** | **mixed** | What the choice Other is called. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
