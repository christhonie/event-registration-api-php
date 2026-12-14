# # RaceDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional]
**name** | **mixed** |  | [optional]
**start_time** | **mixed** | Scheduled or actual start of the race. | [optional]
**min_entries** | **mixed** | Configuration: Minimum number of entries required to host this race. | [optional]
**max_entries** | **mixed** | Configuration: Maximum number of entries for this race. | [optional]
**distance_meters** | **mixed** | Distance of this race. | [optional]
**laps** | **mixed** | How many laps the race covers on a lapped course; null on a course that is not lapped. The race&#39;s distance is its laps times the course&#39;s lap length (the course&#39;s distanceMeters). Omitted on a full or partial update keeps the stored laps; null clears them. | [optional]
**duration_seconds** | **mixed** | Duration of this race. This is an estimation prior to the race and the actual after the race. | [optional]
**active** | **mixed** | Indicate if this race is going to happen or has happened. |
**status** | **mixed** | Race lifecycle status. |
**end_time** | **mixed** | Time when timing for the group ended. | [optional]
**finish_time** | **mixed** | Time when the first participant in this group finished. | [optional]
**finish_duration_milli_seconds** | **mixed** | The race duration in milli seconds of the fastest Participant in this group. | [optional]
**event_race_type** | [**\Idealogic\RegistrationAPI\Model\EventRaceTypeDTO**](EventRaceTypeDTO.md) |  |
**course** | [**\Idealogic\RegistrationAPI\Model\CourseDTO**](CourseDTO.md) |  |
**event_category** | [**\Idealogic\RegistrationAPI\Model\EventCategoryDTO**](EventCategoryDTO.md) |  |
**config** | [**\Idealogic\RegistrationAPI\Model\RaceTypeConfigDTO**](RaceTypeConfigDTO.md) | The configuration to be used for this race | [optional]
**moved** | **mixed** | Set only in the response to adding a race, or to an update that makes it inactive or active again: how many participants moved to another start group (ADO #2554, #2855). | [optional] [readonly]
**entries** | **mixed** | The race&#39;s entries (ADO #2538): the active participants of its category who entered its race type; for a race category&#39;s race, the sum over the categories it draws from. Set when races are read. Ignored on write. | [optional] [readonly]
**has_results** | **mixed** | Whether the race has results (ADO #2848): an active result set holds a result for it, drafts included. Its course and laps are then fixed, and it cannot be grouped, ungrouped or removed. Set when races are read. Ignored on write. | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
