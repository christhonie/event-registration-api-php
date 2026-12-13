# # EventResultSetDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  | [optional]
**kind** | **mixed** | RACE_RESULTS is the only kind that is published. LAP_ADJUSTED, SEEDING and OTHER are shown to administrators only. | [optional]
**state** | **mixed** |  | [optional]
**race_id** | **mixed** |  | [optional]
**race_name** | **mixed** |  | [optional]
**race_start_time** | **mixed** |  | [optional]
**result_count** | **mixed** | The number of results in the set; zero for a set with none. | [optional]
**approved_by** | **mixed** | Who approved the set; absent unless it is approved. | [optional]
**approved_on** | **mixed** |  | [optional]
**last_update** | **mixed** | When an import last created or changed the set. Absent for sets imported before it was recorded. | [optional]
**corrected** | **mixed** | True when the set is a correction: a new version of a set that was published, made by an import over it. It starts provisional, so the race stays in public view until the correction is approved. | [optional]
**custom_list1_name** | **mixed** | The label of custom-list column 1 (school, club), from the set or else the event; absent when unused. | [optional]
**custom_list2_name** | **mixed** |  | [optional]
**custom_list3_name** | **mixed** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
