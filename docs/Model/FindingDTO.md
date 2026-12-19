# # FindingDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**severity** | **mixed** | ERROR: the event will not run as configured. WARNING: missing or doubtful, and may be accepted. | [optional]
**code** | **mixed** | Stable identifier of the check, for example NO_CSA_EVENT_ID. | [optional]
**message** | **mixed** | What is wrong, in the operator&#39;s words. | [optional]
**page** | **mixed** | The page that fixes it. Not always the area the finding is reported under. | [optional]
**place** | **mixed** | The place on the page that fixes it, for example federation; absent for the page as a whole. | [optional]
**item** | **mixed** | The row within the place, where the finding belongs to one: a custom list number (\&quot;1\&quot; to \&quot;3\&quot;), a registration process step&#39;s question type (for example \&quot;TCA\&quot;), or a Races matrix cell as \&quot;&lt;event category id&gt;:&lt;event race type id&gt;\&quot;. Absent for the place as a whole. | [optional]
**refuses_entrants** | **mixed** | True for an error that refuses entrants: while it stands a registration is refused. An open event asks before a save, and before opening registration, that would leave one. False otherwise. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
