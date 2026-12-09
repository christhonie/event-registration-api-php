# # MergeConfirmationRequiredProblem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **mixed** |  | [optional]
**title** | **mixed** | The HTTP status phrase, Conflict. |
**status** | **mixed** |  |
**detail** | **mixed** | Why the merge was refused, written for the operator: every merge is confirmed by a person, and whether the assessment supports this one, with its match score. |
**instance** | **mixed** |  | [optional]
**message** | **mixed** | The translation key of the refusal, error.confirmationrequired. |
**params** | **mixed** | The entity the refusal concerns. |
**path** | **mixed** | The request path. |
**eligibility** | [**\Idealogic\RegistrationAPI\Model\PersonMergeEligibilityDTO**](PersonMergeEligibilityDTO.md) | The assessment of the pair: whether it is eligible, its match score, and which details agree and which disagree. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
