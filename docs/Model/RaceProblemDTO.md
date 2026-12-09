# # RaceProblemDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **mixed** | NO_RACE: participants entered and the rule finds no race. TWO_RACES: the rule finds more than one race. | [optional]
**event_category_id** | **mixed** |  | [optional]
**event_category_name** | **mixed** |  | [optional]
**event_race_type_id** | **mixed** |  | [optional]
**event_race_type_name** | **mixed** |  | [optional]
**participants** | **mixed** | The active participants of the category who entered the race type: those on no start list, or on more than one. | [optional]
**races** | **mixed** | The races the rule finds, for TWO_RACES; empty for NO_RACE. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
