# # PrefillParam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id_code** | **string** |  | [optional]
**first_name** | **string** |  | [optional]
**last_name** | **string** |  | [optional]
**email** | **string** |  | [optional]
**signature_id** | **string** |  | [optional]
**editable** | **bool** |  | [optional] [default to true]
**signature_type** | **string** | How the document is signed: &#x60;draw&#x60;, the signer draws their signature; &#x60;simple-electronic-signature&#x60;, the signed document is sealed with a Simple Electronic Signature; &#x60;draw-simple-electronic-signature&#x60;, both. Null for the organization&#39;s signing settings. The two with a Simple Electronic Signature need it on the pricing plan; without it, the request is refused with a 422. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
