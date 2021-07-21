# Module: Math/hash

## Table of contents

### Functions

- [hash](../wiki/Math.hash#hash)
- [hashAsync](../wiki/Math.hash#hashasync)

## Functions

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

[src/Math/hash.ts:5](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/Math/hash.ts#L5)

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

[src/Math/hash.ts:31](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/Math/hash.ts#L31)
