[@gyldendal/kobber-components](../wiki/modules) / [animation-registry](../wiki/animation-registry) / setDefaultAnimation

> **setDefaultAnimation**(`animationName`, `animation`): `void`

Defined in: [packages/kobber-components/src/base/utilities/animation-registry.ts:45](https://github.com/GyldendalDigital/kobber/blob/090f73f0ca1fe6cdd6ae30e662caa66df6712193/packages/kobber-components/src/base/utilities/animation-registry.ts#L45)

Sets a default animation. Components should use the `name.animation` for primary animations and `name.part.animation`
for secondary animations, e.g. `dialog.show` and `dialog.overlay.show`. For modifiers, use `drawer.showTop`.

## Parameters

### animationName

`string`

### animation

`null` | `ElementAnimation`

## Returns

`void`
