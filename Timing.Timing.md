# Module: Timing/Timing

## Table of contents

### Functions

- [delay](../wiki/Timing.Timing#delay)
- [doOnce](../wiki/Timing.Timing#doonce)
- [retriggerableDelay](../wiki/Timing.Timing#retriggerabledelay)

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

[src/Timing/Timing.ts:6](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/Timing/Timing.ts#L6)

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

[src/Timing/Timing.ts:31](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/Timing/Timing.ts#L31)

___

### retriggerableDelay

▸ **retriggerableDelay**(`callback`, `ms`): `void`

Sets a timer that will get reset on the next call

**`async`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | () => `void` |
| `ms` | `number` |

#### Returns

`void`

#### Defined in

[src/Timing/Timing.ts:16](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/Timing/Timing.ts#L16)
