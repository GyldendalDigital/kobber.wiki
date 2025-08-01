[@gyldendal/kobber-components](../wiki/modules) / [animation-registry](../wiki/animation-registry) / setDefaultAnimation

> **setDefaultAnimation**(`animationName`, `animation`): `void`

Defined in: [packages/kobber-components/src/base/utilities/animation-registry.ts:45](https://github.com/GyldendalDigital/kobber/blob/6acf36823d8dd16e8b8d9b1de6ca1c3ee5b92311/packages/kobber-components/src/base/utilities/animation-registry.ts#L45)

Sets a default animation. Components should use the `name.animation` for primary animations and `name.part.animation`
for secondary animations, e.g. `dialog.show` and `dialog.overlay.show`. For modifiers, use `drawer.showTop`.

## Parameters

### animationName

`string`

### animation

`null` | `ElementAnimation`

## Returns

`void`
