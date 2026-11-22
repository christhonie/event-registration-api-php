# # ContributionDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entries** | [**\Idealogic\RegistrationAPI\Model\Entries**](Entries.md) |  | [optional]
**other_lines** | [**\Idealogic\RegistrationAPI\Model\OtherLines**](OtherLines.md) |  | [optional]
**received** | **mixed** |  | [optional]
**received_total** | **mixed** |  | [optional]
**fees** | **mixed** | Provider fees on the money received, wherever it landed. | [optional]
**entry_fees** | **mixed** | Of the fees, those on entries&#39; lines; the rest are on the other lines. | [optional]
**estimated_fees** | **mixed** | Of the fees, those still estimates: calculated from the processor&#39;s schedule until its statement gives the actual fee. The rest are actual, or final where the processor issues no statement. | [optional]
**fee_variance** | **mixed** | Of the fees, the differences posted when an actual fee replaced its estimate: the actual less the estimate, positive when the actual was more. | [optional]
**charges** | **mixed** |  | [optional]
**net** | **mixed** | Received, less fees and charges. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
