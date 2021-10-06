[@frank-mayer/photon](README.md) / Exports

# @frank-mayer/photon

## Table of contents

### Enumerations

- [RouterEventPhase](enums/RouterEventPhase.md)

### Classes

- [DomFrame](classes/DomFrame.md)
- [MultiLanguageRouter](classes/MultiLanguageRouter.md)
- [Router](classes/Router.md)
- [RouterEvent](classes/RouterEvent.md)

### Interfaces

- [MultiLanguageRouterOptions](interfaces/MultiLanguageRouterOptions.md)
- [RouterEventMap](interfaces/RouterEventMap.md)
- [RouterOptions](interfaces/RouterOptions.md)

### Type aliases

- [AdditionalOptions](modules.md#additionaloptions)
- [language](modules.md#language)

### Functions

- [delay](modules.md#delay)
- [doOnce](modules.md#doonce)
- [hash](modules.md#hash)
- [hashAsync](modules.md#hashasync)
- [retriggerableDelay](modules.md#retriggerabledelay)

## Type aliases

### AdditionalOptions

Ƭ **AdditionalOptions**: `Object`

#### Index signature

▪ [key: `string`]: `primitive` \| `Set`<`primitive`\> \| `Map`<`primitive`, `primitive`\> \| `primitive`[]

#### Defined in

[DOM/Router.ts:6](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L6)

___

### language

Ƭ **language**: ``"ab"`` \| ``"aa"`` \| ``"af"`` \| ``"ak"`` \| ``"sq"`` \| ``"am"`` \| ``"ar"`` \| ``"an"`` \| ``"hy"`` \| ``"as"`` \| ``"av"`` \| ``"ae"`` \| ``"ay"`` \| ``"az"`` \| ``"bm"`` \| ``"ba"`` \| ``"eu"`` \| ``"be"`` \| ``"bn"`` \| ``"bh"`` \| ``"bi"`` \| ``"bs"`` \| ``"br"`` \| ``"bg"`` \| ``"my"`` \| ``"ca"`` \| ``"ch"`` \| ``"ce"`` \| ``"ny"`` \| ``"zh"`` \| ``"cv"`` \| ``"kw"`` \| ``"co"`` \| ``"cr"`` \| ``"hr"`` \| ``"cs"`` \| ``"da"`` \| ``"dv"`` \| ``"nl"`` \| ``"dz"`` \| ``"en"`` \| ``"eo"`` \| ``"et"`` \| ``"ee"`` \| ``"fo"`` \| ``"fj"`` \| ``"fi"`` \| ``"fr"`` \| ``"ff"`` \| ``"gl"`` \| ``"ka"`` \| ``"de"`` \| ``"el"`` \| ``"gn"`` \| ``"gu"`` \| ``"ht"`` \| ``"ha"`` \| ``"he"`` \| ``"hz"`` \| ``"hi"`` \| ``"ho"`` \| ``"hu"`` \| ``"ia"`` \| ``"id"`` \| ``"ie"`` \| ``"ga"`` \| ``"ig"`` \| ``"ik"`` \| ``"io"`` \| ``"is"`` \| ``"it"`` \| ``"iu"`` \| ``"ja"`` \| ``"jv"`` \| ``"kl"`` \| ``"kn"`` \| ``"kr"`` \| ``"ks"`` \| ``"kk"`` \| ``"km"`` \| ``"ki"`` \| ``"rw"`` \| ``"ky"`` \| ``"kv"`` \| ``"kg"`` \| ``"ko"`` \| ``"ku"`` \| ``"kj"`` \| ``"la"`` \| ``"lb"`` \| ``"lg"`` \| ``"li"`` \| ``"ln"`` \| ``"lo"`` \| ``"lt"`` \| ``"lu"`` \| ``"lv"`` \| ``"gv"`` \| ``"mk"`` \| ``"mg"`` \| ``"ms"`` \| ``"ml"`` \| ``"mt"`` \| ``"mi"`` \| ``"mr"`` \| ``"mh"`` \| ``"mn"`` \| ``"na"`` \| ``"nv"`` \| ``"nd"`` \| ``"ne"`` \| ``"ng"`` \| ``"nb"`` \| ``"nn"`` \| ``"no"`` \| ``"ii"`` \| ``"nr"`` \| ``"oc"`` \| ``"oj"`` \| ``"cu"`` \| ``"om"`` \| ``"or"`` \| ``"os"`` \| ``"pa"`` \| ``"pi"`` \| ``"fa"`` \| ``"pl"`` \| ``"ps"`` \| ``"pt"`` \| ``"qu"`` \| ``"rm"`` \| ``"rn"`` \| ``"ro"`` \| ``"ru"`` \| ``"sa"`` \| ``"sc"`` \| ``"sd"`` \| ``"se"`` \| ``"sh"`` \| ``"sm"`` \| ``"sg"`` \| ``"sr"`` \| ``"gd"`` \| ``"sn"`` \| ``"si"`` \| ``"sk"`` \| ``"sl"`` \| ``"so"`` \| ``"st"`` \| ``"es"`` \| ``"su"`` \| ``"sw"`` \| ``"ss"`` \| ``"sv"`` \| ``"ta"`` \| ``"te"`` \| ``"tg"`` \| ``"th"`` \| ``"ti"`` \| ``"bo"`` \| ``"tk"`` \| ``"tl"`` \| ``"tn"`` \| ``"to"`` \| ``"tr"`` \| ``"ts"`` \| ``"tt"`` \| ``"tw"`` \| ``"ty"`` \| ``"ug"`` \| ``"uk"`` \| ``"ur"`` \| ``"uz"`` \| ``"ve"`` \| ``"vi"`` \| ``"vo"`` \| ``"wa"`` \| ``"cy"`` \| ``"wo"`` \| ``"fy"`` \| ``"xh"`` \| ``"yi"`` \| ``"yo"`` \| ``"za"`` \| ``"zu"``

[ISO-639-1](https://www.iso.org/iso-639-language-codes.html) Language codes

#### Defined in

[DOM/MultiLanguageRouter.ts:6](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/MultiLanguageRouter.ts#L6)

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

[Timing.ts:6](https://github.com/Frank-Mayer/photon/blob/dfc9df9/Timing.ts#L6)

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

[Timing.ts:38](https://github.com/Frank-Mayer/photon/blob/dfc9df9/Timing.ts#L38)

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

[Math/hash.ts:5](https://github.com/Frank-Mayer/photon/blob/dfc9df9/Math/hash.ts#L5)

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

[Math/hash.ts:31](https://github.com/Frank-Mayer/photon/blob/dfc9df9/Math/hash.ts#L31)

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

[Timing.ts:16](https://github.com/Frank-Mayer/photon/blob/dfc9df9/Timing.ts#L16)
