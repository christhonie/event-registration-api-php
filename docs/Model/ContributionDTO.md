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
**on_behalf** | **mixed** | Paid by the service provider to suppliers on the organiser&#39;s behalf for this event: a cost of the event, so it comes off the net. In the balance it is paid over, the pair&#39;s, so it does not come off the event&#39;s part in the balance. | [optional]
**net** | **mixed** | Received, less fees, charges and what was paid on the organiser&#39;s behalf. | [optional]
**received_by_service_provider** | **mixed** | Of the received, into the service provider&#39;s processors: the event&#39;s money with the provider. | [optional]
**received_by_organiser** | **mixed** | Of the received, into the organiser&#39;s own processors: already the organiser&#39;s, and not in the balance. Information. | [optional]
**provider_fees** | **mixed** | Of the fees, the provider fees the organiser bears on the money with the service provider. Fees on the organiser&#39;s own processors are its own, and not among them. | [optional]
**balance** | **mixed** | The event&#39;s part in the balance between the service provider and the organiser: received by the service provider, less provider fees and charges. What is paid over is the pair&#39;s, not an event&#39;s. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
