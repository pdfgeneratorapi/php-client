# # MakeAccessibleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_url** | **string** | Public URL to a PDF document |
**options** | [**\PDFGeneratorAPI\Model\AccessibilityOption[]**](AccessibilityOption.md) | The steps to run. Only the listed steps run; an empty list runs the defaults. | [optional]
**name** | **string** | Name for the PDF file | [optional]
**output** | **string** | Returned document output format | [optional] [default to 'base64']
**metadata** | [**\PDFGeneratorAPI\Model\MetadataParam**](MetadataParam.md) |  | [optional]
**file_base64** | **string** | PDF document in base64 encoded string format |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
