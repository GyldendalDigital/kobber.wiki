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

[packages/kobber-components/src/utils/color.ts:8](https://github.com/GyldendalDigital/kobber/blob/42398d2375d047cda7b4894929aab843b6d0d140/packages/kobber-components/src/utils/color.ts#L8)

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

[packages/kobber-components/src/utils/color.ts:22](https://github.com/GyldendalDigital/kobber/blob/42398d2375d047cda7b4894929aab843b6d0d140/packages/kobber-components/src/utils/color.ts#L22)
