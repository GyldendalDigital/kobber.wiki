[@gyldendal/kobber-components](../wiki/modules) / [replace](../wiki/replace) / Replace

> **Replace**\<`T`, `S`, `D`, `A`\>: `T` *extends* `` `${infer L}${S}${infer R}` `` ? [`Replace`](../wiki/replace.TypeAlias.Replace)\<`R`, `S`, `D`, `` `${A}${L}${D}` ``\> : `` `${A}${T}` ``

Defined in: [packages/kobber-components/src/utils/replace.ts:6](https://github.com/GyldendalDigital/kobber/blob/62f9f21dee7fcd01c4fc850300a5b6c3f6bd1228/packages/kobber-components/src/utils/replace.ts#L6)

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
