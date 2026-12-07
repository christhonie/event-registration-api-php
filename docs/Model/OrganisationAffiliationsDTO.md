# # OrganisationAffiliationsDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organisation** | [**\Idealogic\RegistrationAPI\Model\RepresentedOrganisationDTO**](RepresentedOrganisationDTO.md) |  |
**affiliations** | **mixed** | One per period, newest first. |
**affiliated_today** | **mixed** | Whether the organisation counts as affiliated today, by the rule event entry uses. |
**affiliated_until** | **mixed** | The last day on which it counts, where it counts today. | [optional]
**through_previous_period** | **mixed** | True when it counts today only through the previous period. affiliatedUntil is then the date to renew by. |
**open_to_affiliate** | **mixed** | Periods open today for which the organisation holds no affiliation. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
