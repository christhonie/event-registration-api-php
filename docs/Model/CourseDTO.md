# # CourseDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  |
**display_name** | **mixed** | Used for reports and displays. | [optional]
**distance_meters** | **mixed** | The distance of the course in metres. On a lapped course this is the length of one lap; there is no separate lap-length field, and the lap count is on each race. | [optional]
**code** | **mixed** | Short code shown on the race matrix (ADO #2302); unique within the event, stored upper case. Send null to clear it; leave it out of an update to keep it. | [optional]
**effective_code** | **mixed** | The code to show for this course: the stored code, else one derived from the name. A derived code is not stored and not guaranteed unique within the event. | [optional] [readonly]
**lapped** | **mixed** | Whether the course is ridden in laps (a velodrome) or once (a route). On a lapped course distanceMeters is the lap length and each race holds its laps. Omitted on a full update keeps the stored value; omitted on create means false. | [optional]
**laps_for_races** | **mixed** | Only when an update turns the course lapped and races are on it: the lap count those races take. Required then (lapsRequired). Not stored on the course and never returned. | [optional]
**event** | [**\Idealogic\RegistrationAPI\Model\EventDTO**](EventDTO.md) | A course is owned by an event. |
**type** | [**\Idealogic\RegistrationAPI\Model\CourseTypeDTO**](CourseTypeDTO.md) | For regulation tracks this indicates the type. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
