# Module: isElementType

## Functions

### isElementType

▸ **isElementType**\<`T`\>(`value`, `ElementClass`): value is T

Type guard for narrowing an element's type.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Element` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` \| ``null`` \| `Element` |
| `ElementClass` | () => `Element` |
| `ElementClass.prototype` | `Element` |

#### Returns

value is T

**`Example`**

Example using a native element

```ts

if(isElementType<HTMLAnchorElement>(myElement, HTMLAnchorElement)) {
  console.log(myElement.href);
}
```

**`Example`**

Example using a web component

```ts
if(isElementType<MyWebComponent>(myElement, MyWebComponent)) {
  console.log(myElement.customProperty);
}
```

#### Defined in

[packages/kobber-components/src/utils/isElementType.ts:25](https://github.com/GyldendalDigital/kobber/blob/c6646e243b0fade9a042d24eef16a302d2e52a72/packages/kobber-components/src/utils/isElementType.ts#L25)
