# # BillingDetailsDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mode** | **mixed** | PERSONAL: the buyer, billed as themselves; only the address is read and the invoice goes to the buyer&#39;s own email. COMPANY: a company the buyer bills. Without a mode the billing section is ignored and nothing held changes. | [optional]
**company_name** | **mixed** | The company billed. COMPANY only. WooCommerce billing_company. | [optional]
**address** | [**\Idealogic\RegistrationAPI\Model\BillingAddressDTO**](BillingAddressDTO.md) | The billing address, in either mode. | [optional]
**email** | **mixed** | The company&#39;s invoice email. COMPANY only: the buyer&#39;s own email travels in the order&#39;s email. | [optional]
**vat_number** | **mixed** | The company&#39;s VAT number. COMPANY only. Order meta billing_vat. | [optional]
**registration_number** | **mixed** | The company&#39;s registration number. COMPANY only. Order meta billing_regno. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
