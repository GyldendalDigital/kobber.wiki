[@gyldendal/kobber-components](../wiki/modules) / [animation-registry](../wiki/animation-registry) / setDefaultAnimation

> **setDefaultAnimation**(`animationName`, `animation`): `void`

Defined in: [packages/kobber-components/src/base/utilities/animation-registry.ts:45](https://github.com/GyldendalDigital/kobber/blob/fd27a7766e8d731456e555827b568d3b3d42a672/packages/kobber-components/src/base/utilities/animation-registry.ts#L45)

Sets a default animation. Components should use the `name.animation` for primary animations and `name.part.animation`
for secondary animations, e.g. `dialog.show` and `dialog.overlay.show`. For modifiers, use `drawer.showTop`.

## Parameters

### animationName

`string`

### animation

`null` | `ElementAnimation`

## Returns

`void`
