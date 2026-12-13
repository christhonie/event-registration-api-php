# # ResultSetDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  | [optional]
**state** | **mixed** |  | [optional]
**kind** | **mixed** | What the set holds. Set by the server when it creates the set, and ignored on create and update: RACE_RESULTS is the only kind that is published. | [optional] [readonly]
**active** | **mixed** |  |
**gender** | **mixed** |  | [optional]
**approved_by** | **mixed** |  | [optional]
**approved_on** | **mixed** |  | [optional]
**custom_list1_name** | **mixed** |  | [optional]
**custom_list2_name** | **mixed** |  | [optional]
**custom_list3_name** | **mixed** |  | [optional]
**last_update** | **mixed** |  | [optional]
**replaced_on** | **mixed** | When this version was superseded by a clone. Null while it is the current version. Set only when the version is retired. | [optional] [readonly]
**leaderboard_id** | **mixed** | The leaderboard this standing materialises. Null for result sets that are not standings. Set only by leaderboard materialisation. | [optional] [readonly]
**error_message** | **mixed** | On a FAILED draft, the cause of the latest failed recalculation of the standing it would replace. Null otherwise. Set only by leaderboard materialisation. | [optional] [readonly]
**replaces** | [**\Idealogic\RegistrationAPI\Model\ResultSetDTO**](ResultSetDTO.md) |  | [optional]
**series** | [**\Idealogic\RegistrationAPI\Model\SeriesDTO**](SeriesDTO.md) |  | [optional]
**event** | [**\Idealogic\RegistrationAPI\Model\EventDTO**](EventDTO.md) |  | [optional]
**event_category** | [**\Idealogic\RegistrationAPI\Model\EventCategoryDTO**](EventCategoryDTO.md) |  | [optional]
**race** | [**\Idealogic\RegistrationAPI\Model\RaceDTO**](RaceDTO.md) |  | [optional]
**start_group** | [**\Idealogic\RegistrationAPI\Model\StartGroupDTO**](StartGroupDTO.md) |  | [optional]
**custom_list1** | [**\Idealogic\RegistrationAPI\Model\CustomListDTO**](CustomListDTO.md) | Custom code list 1 - Codes from this list can be used for participant list_1 entries. | [optional]
**custom_list2** | [**\Idealogic\RegistrationAPI\Model\CustomListDTO**](CustomListDTO.md) | Custom code list 2 - Codes from this list can be used for participant list_2 entries. | [optional]
**custom_list3** | [**\Idealogic\RegistrationAPI\Model\CustomListDTO**](CustomListDTO.md) | Custom code list 3 - Codes from this list can be used for participant list_3 entries. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
