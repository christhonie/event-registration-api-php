# # TagTypeDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional]
**name** | **mixed** |  | [optional]
**description** | **mixed** |  | [optional]
**format** | **mixed** | Format string, using Java String.format() specification, to display the tag number based on the sequence number. A mandatory %d field has to be provided. | [optional]
**valid_from** | **mixed** | The default and earliest date tags of this type can be valid. |
**valid_to** | **mixed** | The default and latest date tags of this type can be valid. Leave blank to leave unconstrained. | [optional]
**organisation** | [**\Idealogic\RegistrationAPI\Model\OrganisationDTO**](OrganisationDTO.md) | The organisation that owns this tag type. Set from the caller&#39;s current organisation on create and kept on update. | [optional] [readonly]
**kind** | **mixed** | What the type holds: STOCK, EMBEDDED or STANDALONE. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
