# Module: color

## Functions

### isValidColor

▸ **isValidColor**(`color`): `boolean`

Not supporting hsl or color names like "red"

#### Parameters

| Name | Type |
| :------ | :------ |
| `color` | `string` |

#### Returns

`boolean`

#### Defined in

[packages/kobber-components/src/utils/color.ts:8](https://github.com/GyldendalDigital/kobber/blob/41615929b59f65bed4930ecb3ae710c1d15eeb01/packages/kobber-components/src/utils/color.ts#L8)

___

### parseToRgb

▸ **parseToRgb**(`color`): `RgbColor` \| `RgbaColor`

Borrowed from
[polished](https://github.com/styled-components/polished/blob/main/src/color/parseToRgb.js)

#### Parameters

| Name | Type |
| :------ | :------ |
| `color` | `string` |

#### Returns

`RgbColor` \| `RgbaColor`

#### Defined in

[packages/kobber-components/src/utils/color.ts:22](https://github.com/GyldendalDigital/kobber/blob/41615929b59f65bed4930ecb3ae710c1d15eeb01/packages/kobber-components/src/utils/color.ts#L22)
