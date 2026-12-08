# # CourseDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  |
**display_name** | **mixed** | Used for reports and displays. | [optional]
**distance_meters** | **mixed** | The distance of the course in metres. On a lapped course this is the length of one lap; there is no separate lap-length field, and the lap count is on each race. | [optional]
**lapped** | **mixed** | Whether the course is ridden in laps (a velodrome) or once (a route). On a lapped course distanceMeters is the lap length and each race holds its laps. Omitted on a full update keeps the stored value; omitted on create means false. | [optional]
**event** | [**\Idealogic\RegistrationAPI\Model\EventDTO**](EventDTO.md) | A course is owned by an event. |
**type** | [**\Idealogic\RegistrationAPI\Model\CourseTypeDTO**](CourseTypeDTO.md) | For regulation tracks this indicates the type. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
