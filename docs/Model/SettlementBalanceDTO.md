# # SettlementBalanceDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_provider_id** | **mixed** |  | [optional]
**organiser_id** | **mixed** |  | [optional]
**as_at** | **mixed** |  | [optional]
**invoiced** | **mixed** | What the pair&#39;s events&#39; entries charge, once per rider. Information. | [optional]
**outstanding_raced** | [**\Idealogic\RegistrationAPI\Model\CountedAmountDTO**](CountedAmountDTO.md) | Still owed by riders who raced. Information: unpaid entries never change what is due. | [optional]
**outstanding_not_raced** | [**\Idealogic\RegistrationAPI\Model\CountedAmountDTO**](CountedAmountDTO.md) | Still owed by riders who did not race. Information. | [optional]
**unpriced** | **mixed** | Entry lines whose amount cannot be known, having a discount but no net: counted as entries, but left out of invoiced and outstanding, as sale posting leaves them unposted. Information. | [optional]
**received** | **mixed** | Money received for the organiser, by processor: the provider&#39;s and the organiser&#39;s own. | [optional]
**received_by_service_provider** | **mixed** | Received into the provider&#39;s processors: what the balance starts from. | [optional]
**received_by_organiser** | **mixed** | Received into the organiser&#39;s own processors for the pair&#39;s events: already the organiser&#39;s. Information. | [optional]
**provider_fees** | **mixed** | Provider fees the organiser bears on the money with the provider. | [optional]
**charges** | **mixed** | The provider&#39;s charges, on money in either company&#39;s processors. | [optional]
**paid_over** | [**\Idealogic\RegistrationAPI\Model\PaidOver**](PaidOver.md) |  | [optional]
**other** | **mixed** | Anything else posted between the two, so the lines always sum to the balance; normally zero. | [optional]
**balance** | **mixed** | What the provider holds for the organiser; negative when the organiser owes it. | [optional]
**held** | [**\Idealogic\RegistrationAPI\Model\Held**](Held.md) |  | [optional]
**net_due** | **mixed** | The balance less what is held pending resolution: payable to the organiser, or owed to the provider when negative. | [optional]
**owed_to** | **mixed** | ORGANISER, SERVICE_PROVIDER or NONE. | [optional]
**books_agree** | **mixed** | Whether the provider&#39;s books mirror the organiser&#39;s for the pair. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
