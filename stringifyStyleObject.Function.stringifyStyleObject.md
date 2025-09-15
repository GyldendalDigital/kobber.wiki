[@gyldendal/kobber-components](../wiki/modules) / [stringifyStyleObject](../wiki/stringifyStyleObject) / stringifyStyleObject

> **stringifyStyleObject**(`selector`, `styles`): `string`

Defined in: [packages/kobber-components/src/base/utilities/stringifyStyleObject.ts:78](https://github.com/GyldendalDigital/kobber/blob/6ed7f9036005f92e495d2b7b043e3f2463e9f05c/packages/kobber-components/src/base/utilities/stringifyStyleObject.ts#L78)

Converts an object with CSS properties and values to a CSS string using <a href="https://stylis.js.org/">stylis</a>.<br />
Useful for adding responsive properties to web components.

## Parameters

### selector

`string`

### styles

`Readonly`\<`CssDeclarations`\>

## Returns

`string`

## Examples

Example using media queries.

```ts
stringifyStyleObject(
  ".grid",
  {
    display: "grid",
    "grid-template-columns": {
      "(max-width: 639px)": "repeat(4, 1fr)",
      "(min-width: 640px)": "repeat(6, 1fr)"
    }
  })
```

Outputs a string which can then be rendered into a `<style>`-element:

```css
.grid {
  display: grid;
}

@media (max-width: 639px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 640px) {
  .grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

Can be used as responsive properties in Lit elements:

```ts
@customElement("my-grid")
export class MyGrid extends LitElement {

  @property({ attribute: "grid-template-columns" })
  gridTemplateColumns?: string | Record<string, string>;

  render() {
    return html`
      <style>
        ${stringifyStyleObject(":host", { gridTemplateColumns: this.gridTemplateColumns })}
      </style>
      <slot />
    `;
  }
}
```

```html
<my-grid
  .gridTemplateColumns={{
    "(max-width: 639px)": "repeat(4, 1fr)",
    "(min-width: 640px)": "repeat(6, 1fr)",
  }}
></my-grid>
```
