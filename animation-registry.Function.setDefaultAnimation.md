[@gyldendal/kobber-components](../wiki/modules) / [animation-registry](../wiki/animation-registry) / setDefaultAnimation

> **setDefaultAnimation**(`animationName`, `animation`): `void`

Defined in: [packages/kobber-components/src/base/utilities/animation-registry.ts:45](https://github.com/GyldendalDigital/kobber/blob/8c24e46b945b929e7c95e66a7ffb1735c7c9aef4/packages/kobber-components/src/base/utilities/animation-registry.ts#L45)

Sets a default animation. Components should use the `name.animation` for primary animations and `name.part.animation`
for secondary animations, e.g. `dialog.show` and `dialog.overlay.show`. For modifiers, use `drawer.showTop`.

## Parameters

### animationName

`string`

### animation

`null` | `ElementAnimation`

## Returns

`void`
