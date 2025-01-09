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

[packages/kobber-components/src/utils/contrast.ts:75](https://github.com/GyldendalDigital/kobber/blob/e5f506ec18dd3b09d2eba0ef0cac0dd9b4611fb3/packages/kobber-components/src/utils/contrast.ts#L75)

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

[packages/kobber-components/src/utils/contrast.ts:16](https://github.com/GyldendalDigital/kobber/blob/e5f506ec18dd3b09d2eba0ef0cac0dd9b4611fb3/packages/kobber-components/src/utils/contrast.ts#L16)

___

### isContrastCompliant

▸ **isContrastCompliant**(`color1`, `color2`, `isLargeFont`, `complianceLevel?`): `boolean`

WCAG
[minimum contrast](https://www.w3.org/TR/2008/REC-WCAG20-20081211/#visual-audio-contrast-contrast)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `color1` | `string` | `undefined` |
| `color2` | `string` | `undefined` |
| `isLargeFont` | `boolean` | `undefined` |
| `complianceLevel` | ``"AA"`` \| ``"AAA"`` | `"AA"` |

#### Returns

`boolean`

#### Defined in

[packages/kobber-components/src/utils/contrast.ts:58](https://github.com/GyldendalDigital/kobber/blob/e5f506ec18dd3b09d2eba0ef0cac0dd9b4611fb3/packages/kobber-components/src/utils/contrast.ts#L58)
