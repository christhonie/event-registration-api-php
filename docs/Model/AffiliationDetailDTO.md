# # AffiliationDetailDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** | Absent on a not-renewed row for an organisation with no affiliation yet. | [optional]
**organisation_id** | **mixed** |  |
**organisation_name** | **mixed** |  |
**period_id** | **mixed** |  |
**period_name** | **mixed** |  |
**status** | **mixed** | Absent where id is absent. | [optional]
**criteria** | **mixed** |  | [optional]
**valid_from** | **mixed** |  | [optional]
**valid_to** | **mixed** |  | [optional]
**amount_billed** | **mixed** |  | [optional]
**discount** | **mixed** | The discount on the affiliation&#39;s order line. | [optional]
**amount_received** | **mixed** |  | [optional]
**amount_outstanding** | **mixed** | The amount billed, less the discount and the amount received. Zero for a revoked affiliation. |
**orders** | **mixed** | The affiliation&#39;s orders. Usually one. A payment can be split over several, and a cancelled order can sit beside a live one. When a payment was received is read from the order, not from this row. |
**not_renewed** | **mixed** | True when the organisation&#39;s affiliation for the previous period counted and it has no affiliation, or only a draft, for this one. |
**details** | **mixed** | The organisation&#39;s standing details, including its contacts. |
**answers** | **mixed** | The answers given for this period. |
**handled_by** | [**\Idealogic\RegistrationAPI\Model\AffiliationHandledByDTO**](AffiliationHandledByDTO.md) | Absent for an affiliation that no representative went through the form for, such as a seeded one. | [optional]
**representatives** | **mixed** | Everyone linked to the organisation, by name and access only. |
**status_log** | **mixed** | Every change of status, oldest first. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
