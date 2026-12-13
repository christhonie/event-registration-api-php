# # SeriesSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional] [readonly]
**organiser_id** | **mixed** | The organiser the series belongs to. | [optional] [readonly]
**name** | **mixed** |  |
**sanctioning_body** | [**\Idealogic\RegistrationAPI\Model\SeriesRef**](SeriesRef.md) | The sanctioning body; only its id is read on a change. |
**disciplines** | **mixed** | Disciplines, used by an event that names none of its own; only their ids are read on a change. | [optional]
**csa_membership_required** | **mixed** |  |
**csa_license_required** | **mixed** |  |
**allow_uci_license** | **mixed** |  |
**product_day_license** | [**\Idealogic\RegistrationAPI\Model\SeriesRef**](SeriesRef.md) |  | [optional] [readonly]
**product_number_first** | [**\Idealogic\RegistrationAPI\Model\SeriesRef**](SeriesRef.md) |  | [optional] [readonly]
**product_number_add** | [**\Idealogic\RegistrationAPI\Model\SeriesRef**](SeriesRef.md) |  | [optional] [readonly]
**product_tag_first** | [**\Idealogic\RegistrationAPI\Model\SeriesRef**](SeriesRef.md) |  | [optional] [readonly]
**product_tag_add** | [**\Idealogic\RegistrationAPI\Model\SeriesRef**](SeriesRef.md) |  | [optional] [readonly]
**template_choices** | **mixed** | The email templates the series has chosen, by code and name; empty when it has none. | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
