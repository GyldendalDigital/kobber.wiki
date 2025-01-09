# Module: replace

## Type Aliases

### Replace

Ƭ **Replace**\<`T`, `S`, `D`, `A`\>: `T` extends \`$\{infer L}$\{S}$\{infer R}\` ? [`Replace`](../wiki/replace#replace)\<`R`, `S`, `D`, \`$\{A}$\{L}$\{D}\`\> : \`$\{A}$\{T}\`

**`Example`**

```ts
type MyType = Replace<"foo bar", " ", "_">; // "foo_bar"

https://stackoverflow.com/a/71353081
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |
| `S` | extends `string` |
| `D` | extends `string` |
| `A` | extends `string` = ``""`` |

#### Defined in

[packages/kobber-components/src/utils/replace.ts:5](https://github.com/GyldendalDigital/kobber/blob/e5f506ec18dd3b09d2eba0ef0cac0dd9b4611fb3/packages/kobber-components/src/utils/replace.ts#L5)
