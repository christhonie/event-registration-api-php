# # SeriesOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  | [optional]
**sanctioning_body** | [**\Idealogic\RegistrationAPI\Model\SeriesRef**](SeriesRef.md) | The sanctioning body; absent when the series has none. | [optional]
**season_start** | **mixed** | The start of the series&#39; first event; absent when it has no events. | [optional]
**season_end** | **mixed** | The start of the series&#39; last event; absent when it has no events. | [optional]
**event_count** | **mixed** | The number of events in the series. | [optional]
**active_entry_count** | **mixed** | Active entries across the series&#39; events. A cancelled entry is not counted. | [optional]
**not_started** | **mixed** | True when the series has no events. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
