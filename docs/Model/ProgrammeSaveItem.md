# # ProgrammeSaveItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** | The item&#39;s id; null for a new item. | [optional]
**type** | **mixed** | EVENT for an item that starts races; otherwise the kind of other item. |
**name** | **mixed** | The name on the programme. |
**date_time** | **mixed** | An optional time. On a race item it becomes its races&#39; start time; none leaves them as they are. | [optional]
**session_id** | **mixed** | The id of an existing session of the event, or null. | [optional]
**session_key** | **mixed** | The key of a session added in this call, in place of sessionId. | [optional]
**race_ids** | **mixed** | On an EVENT item: the races it starts. Several start together and must be of one race type. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
