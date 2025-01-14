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

[packages/kobber-components/src/utils/replace.ts:5](https://github.com/GyldendalDigital/kobber/blob/a9b05cce2457557369940a49e55fefa4bfedc3c5/packages/kobber-components/src/utils/replace.ts#L5)
