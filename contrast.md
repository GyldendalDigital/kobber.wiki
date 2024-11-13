# Module: contrast

## Functions

### getContrast

▸ **getContrast**(`color1`, `color2`): `number`

WCAG
[contrast ratio](https://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef)

#### Parameters

| Name | Type |
| :------ | :------ |
| `color1` | `string` |
| `color2` | `string` |

#### Returns

`number`

#### Defined in

[packages/kobber-components/src/utils/contrast.ts:75](https://github.com/GyldendalDigital/kobber/blob/41615929b59f65bed4930ecb3ae710c1d15eeb01/packages/kobber-components/src/utils/contrast.ts#L75)

___

### getContrastCompliantColors

▸ **getContrastCompliantColors**(`«destructured»`): `Object`

Returns same colors if WCAG complicant, or adjusted colors if not

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `SafeColorOptions` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `backgroundColor` | `string` |
| `textColor` | `string` |

#### Defined in

[packages/kobber-components/src/utils/contrast.ts:16](https://github.com/GyldendalDigital/kobber/blob/41615929b59f65bed4930ecb3ae710c1d15eeb01/packages/kobber-components/src/utils/contrast.ts#L16)
