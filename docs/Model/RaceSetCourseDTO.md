# # RaceSetCourseDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**race_ids** | **mixed** | The races, all of one event. A race named twice is changed once. |
**course_id** | **mixed** | The course, one of the races&#39; event. |
**laps** | **mixed** | The lap count for races that come onto a lapped course from one that is not lapped. Required when there are any; races moving between lapped courses keep their laps, and races moving onto a course that is not lapped lose them. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
