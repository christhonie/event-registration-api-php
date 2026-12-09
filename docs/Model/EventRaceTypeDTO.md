# # EventRaceTypeDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  | [optional]
**code** | **mixed** | Short code shown on the race matrix (ADO #2302); unique within the event, stored upper case. Send null to clear it; leave it out of an update to keep it. | [optional]
**effective_code** | **mixed** | The code to show for this race type: the stored code, else one derived from this event race type&#39;s name, else, when that name is blank, from the race type&#39;s name. A derived code is not stored and not guaranteed unique within the event. | [optional] [readonly]
**race_type** | [**\Idealogic\RegistrationAPI\Model\RaceTypeDTO**](RaceTypeDTO.md) |  |
**event** | [**\Idealogic\RegistrationAPI\Model\EventDTO**](EventDTO.md) |  |
**event_participants** | **mixed** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
