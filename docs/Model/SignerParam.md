# # SignerParam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id_code** | **string** | Signer&#39;s personal identification code | [optional]
**first_name** | **string** | Signer&#39;s first name | [optional]
**last_name** | **string** | Signer&#39;s last name | [optional]
**email** | **string** | Signer&#39;s email address | [optional]
**signature_id** | **string** | Name of the signature field, without periods. If the document has an empty signature field with this name, the signature fills it, and a &#x60;signature&#x60; image goes in that field&#39;s box. The image&#39;s &#x60;location&#x60; is still required, because its &#x60;page&#x60; must exist in the document and it places the image when the document has no field with this name. A field that is already signed is rejected. Left out, a unique name is generated. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
