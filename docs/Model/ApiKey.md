# ApiKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **\DateTime** |  |
**expires_at** | **\DateTime** | The time the key stops working, if it was created with an expiration date |
**last_used** | **\DateTime** |  |
**name** | **string** |  |
**permissions** | [**\Aternos\HangarApi\Model\NamedPermission[]**](NamedPermission.md) |  |
**project_scoped** | **bool** | Whether the key may only be used on the projects listed below |
**projects** | [**\Aternos\HangarApi\Model\ProjectNamespace[]**](ProjectNamespace.md) | The projects the key is limited to, empty unless the key is project scoped |
**token_identifier** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
