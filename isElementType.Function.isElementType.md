[@gyldendal/kobber-components](../wiki/modules) / [isElementType](../wiki/isElementType) / isElementType

> **isElementType**\<`T`\>(`value`, `ElementClass`): `value is T`

Defined in: [packages/kobber-components/src/utils/isElementType.ts:25](https://github.com/GyldendalDigital/kobber/blob/14df7e2e81df72745c88067f94be73cbd349ee19/packages/kobber-components/src/utils/isElementType.ts#L25)

Type guard for narrowing an element's type.

## Type Parameters

• **T** *extends* `Element`

## Parameters

### value

`undefined` | `null` | `Element`

### ElementClass

() => `Element`

#### prototype

`Element`

## Returns

`value is T`

## Examples

Example using a native element

```ts

if(isElementType<HTMLAnchorElement>(myElement, HTMLAnchorElement)) {
  console.log(myElement.href);
}
```

Example using a web component

```ts
if(isElementType<MyWebComponent>(myElement, MyWebComponent)) {
  console.log(myElement.customProperty);
}
```
