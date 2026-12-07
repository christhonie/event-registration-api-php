# # AffiliatePeriodDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [readonly]
**name** | **mixed** |  |
**valid_from** | **mixed** | The first day organisations may affiliate for the period. |
**valid_to** | **mixed** |  |
**affiliate_type** | [**\Idealogic\RegistrationAPI\Model\RecordRefDTO**](RecordRefDTO.md) | Fixed when the period is created. |
**enrol_process** | [**\Idealogic\RegistrationAPI\Model\RecordRefDTO**](RecordRefDTO.md) | A process that replaces the type&#39;s for this period. | [optional]
**default_criteria** | [**\Idealogic\RegistrationAPI\Model\RecordRefDTO**](RecordRefDTO.md) | The criteria used where no answer selects one. | [optional]
**grace_cut_off** | **mixed** | The last event date for which the affiliations of the period before this one still count. Absent means they stop counting when their own dates end. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
