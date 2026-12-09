# # ProgramSessionDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**event_id** | **mixed** | The event the session belongs to. Read-only: it is taken from the path. | [optional] [readonly]
**day** | **mixed** | The day the session falls on, in the event&#39;s time zone. |
**number** | **mixed** | The session&#39;s number on its day: 1, 2, … Unique with the day within the event. |
**name** | **mixed** | An optional name, such as \&quot;Morning\&quot;. | [optional]
**start_time** | **mixed** | An optional start time on the session&#39;s day, in the event&#39;s time zone. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
