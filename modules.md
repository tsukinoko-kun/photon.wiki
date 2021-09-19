[@frank-mayer/photon](README.md) / Exports

# @frank-mayer/photon

## Table of contents

### Classes

- [DomFrame](classes/DomFrame.md)
- [Router](classes/Router.md)

### Functions

- [delay](modules.md#delay)
- [doOnce](modules.md#doonce)
- [hash](modules.md#hash)
- [hashAsync](modules.md#hashasync)
- [retriggerableDelay](modules.md#retriggerabledelay)

## Functions

### delay

▸ **delay**(`ms`): `Promise`<`void`\>

**`async`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `ms` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[Timing.ts:6](https://github.com/Frank-Mayer/photon/blob/ed72e82/src/Timing.ts#L6)

___

### doOnce

▸ **doOnce**<`T`\>(`callback`, `err?`): `Promise`<`T`\>

The doOnce function executes a callback only one time

**`async`**

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | () => `T` |
| `err?` | () => `any` |

#### Returns

`Promise`<`T`\>

#### Defined in

[Timing.ts:38](https://github.com/Frank-Mayer/photon/blob/ed72e82/src/Timing.ts#L38)

___

### hash

▸ **hash**(`value`, `allowNegative?`): `number`

Simple 32 bit hash.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `string` \| { `toString`: () => `string`  } | `undefined` | - |
| `allowNegative` | `boolean` | `false` | true to use signed 32 bit integer, false to use unsigned 32 bit integer. |

#### Returns

`number`

#### Defined in

[Math/hash.ts:5](https://github.com/Frank-Mayer/photon/blob/ed72e82/src/Math/hash.ts#L5)

___

### hashAsync

▸ **hashAsync**(`value`): `Promise`<`number`\>

SHA-1 160 bit hash.

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` \| { `toString`: () => `string`  } |

#### Returns

`Promise`<`number`\>

#### Defined in

[Math/hash.ts:31](https://github.com/Frank-Mayer/photon/blob/ed72e82/src/Math/hash.ts#L31)

___

### retriggerableDelay

▸ **retriggerableDelay**(`callback`, `ms`): `Promise`<`number`\>

Sets a timer that will get reset on the next call

**`async`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | () => `void` |
| `ms` | `number` |

#### Returns

`Promise`<`number`\>

#### Defined in

[Timing.ts:16](https://github.com/Frank-Mayer/photon/blob/ed72e82/src/Timing.ts#L16)
