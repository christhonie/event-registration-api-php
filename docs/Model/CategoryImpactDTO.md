# # CategoryImpactDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_category_id** | **mixed** | The category checked. | [optional]
**min_age** | **mixed** | The lower age limit checked against: the proposed value, else the category&#39;s current one. Null: no limit. | [optional]
**max_age** | **mixed** | The upper age limit checked against: the proposed value, else the category&#39;s current one. Null: no limit. | [optional]
**gender** | **mixed** | The gender checked against: the proposed value, else the category&#39;s current one. UNKNOWN: any gender. | [optional]
**participants** | **mixed** | Active participants in the category that were checked. | [optional]
**outside** | **mixed** | Of those, how many the proposed values would leave outside the category. | [optional]
**not_checked** | **mixed** | Active participants with no person record, which cannot be checked and are not counted in outside. | [optional]
**participants_outside** | **mixed** | The participants that would fall outside, only those whose person the caller may read. Sent only when details&#x3D;true, as an empty list when nobody falls outside; absent otherwise. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
