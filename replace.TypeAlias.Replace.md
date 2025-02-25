[@gyldendal/kobber-components](../wiki/modules) / [replace](../wiki/replace) / Replace

> **Replace**\<`T`, `S`, `D`, `A`\>: `T` *extends* `` `${infer L}${S}${infer R}` `` ? [`Replace`](../wiki/replace.TypeAlias.Replace)\<`R`, `S`, `D`, `` `${A}${L}${D}` ``\> : `` `${A}${T}` ``

Defined in: [packages/kobber-components/src/utils/replace.ts:6](https://github.com/GyldendalDigital/kobber/blob/deafa3a30eae1a21f4c1a133371656b5e2a64ce9/packages/kobber-components/src/utils/replace.ts#L6)

## Type Parameters

• **T** *extends* `string`

• **S** *extends* `string`

• **D** *extends* `string`

• **A** *extends* `string` = `""`

## Example

```ts
type MyType = Replace<"foo bar", " ", "_">; // "foo_bar"

https://stackoverflow.com/a/71353081
```
