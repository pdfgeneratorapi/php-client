# # SignatureLocationParam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **int** | Page number, starting from 1 |
**left** | **float** | Distance from the left edge of the page to the left edge of the image, in &#x60;unit&#x60; |
**bottom** | **float** | Distance from the bottom edge of the page to the bottom edge of the image, in &#x60;unit&#x60; |
**width** | **float** | Width of the image box, in &#x60;unit&#x60;. Left out, it follows &#x60;height&#x60; and the image&#39;s proportions; with both left out, the image is shown at 96 DPI. | [optional]
**height** | **float** | Height of the image box, in &#x60;unit&#x60;. Left out, it follows &#x60;width&#x60; and the image&#39;s proportions. With both set, the image is fitted inside the box without distortion and centered. | [optional]
**unit** | **string** | Unit of &#x60;left&#x60;, &#x60;bottom&#x60;, &#x60;width&#x60; and &#x60;height&#x60; | [optional] [default to 'cm']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
