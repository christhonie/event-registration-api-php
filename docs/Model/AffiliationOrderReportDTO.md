# # AffiliationOrderReportDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** | The system&#39;s id of the order, where the store knows it. | [optional]
**number** | **mixed** | The system&#39;s order number. | [optional]
**external_id** | **mixed** | The store&#39;s id of the order. |
**status** | **mixed** |  |
**discount** | **mixed** | Total discount on the order. | [optional]
**refund_amount** | **mixed** | Total refunded on the order so far. A smaller total never replaces a larger one. | [optional]
**payment_date_time** | **mixed** |  | [optional]
**payment_amount** | **mixed** |  | [optional]
**gateway_payment** | [**\Idealogic\RegistrationAPI\Model\GatewayPaymentDTO**](GatewayPaymentDTO.md) |  | [optional]
**gateway_refund** | [**\Idealogic\RegistrationAPI\Model\GatewayRefundDTO**](GatewayRefundDTO.md) |  | [optional]
**line_items** | **mixed** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
