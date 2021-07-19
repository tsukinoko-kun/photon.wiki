# Module: Math/hash

## Table of contents

### Functions

- [hash](../wiki/Math.hash#hash)
- [hashAsync](../wiki/Math.hash#hashasync)

## Functions

### hash

▸ **hash**(`value`, `allowNegative?`): `number`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `value` | `string` \| { `toString`: () => `string`  } | `undefined` |
| `allowNegative` | `boolean` | `false` |

#### Returns

`number`

#### Defined in

[src/Math/hash.ts:1](https://github.com/Frank-Mayer/photon/blob/242ef4e/src/Math/hash.ts#L1)

___

### hashAsync

▸ **hashAsync**(`value`): `Promise`<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` \| { `toString`: () => `string`  } |

#### Returns

`Promise`<`number`\>

#### Defined in

[src/Math/hash.ts:24](https://github.com/Frank-Mayer/photon/blob/242ef4e/src/Math/hash.ts#L24)
