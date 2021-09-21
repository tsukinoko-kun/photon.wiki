[@frank-mayer/photon](../README.md) / [Exports](../modules.md) / DomFrame

# Class: DomFrame

Inject code from another html-file into an existing HTMLElement.

## Table of contents

### Constructors

- [constructor](DomFrame.md#constructor)

### Properties

- [basePath](DomFrame.md#basepath)
- [current](DomFrame.md#current)
- [element](DomFrame.md#element)
- [requestOptions](DomFrame.md#requestoptions)

### Methods

- [addEventListener](DomFrame.md#addeventlistener)
- [animate](DomFrame.md#animate)
- [clear](DomFrame.md#clear)
- [getAnimations](DomFrame.md#getanimations)
- [getBoundingClientRect](DomFrame.md#getboundingclientrect)
- [getClassList](DomFrame.md#getclasslist)
- [getClientRects](DomFrame.md#getclientrects)
- [getHtmlRef](DomFrame.md#gethtmlref)
- [getRequestOptions](DomFrame.md#getrequestoptions)
- [getStyle](DomFrame.md#getstyle)
- [inject](DomFrame.md#inject)
- [overwrite](DomFrame.md#overwrite)
- [scrollIntoView](DomFrame.md#scrollintoview)
- [setRequestOptions](DomFrame.md#setrequestoptions)

## Constructors

### constructor

• **new DomFrame**(`selector`, `basePath?`)

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `selector` | `string` | `undefined` | DOM query selector for the target Element |
| `basePath` | `string` | `"/"` | the root location used to resolve the requested files (default is server root) |

#### Defined in

[DOM/DomFrame.ts:24](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L24)

## Properties

### basePath

• `Private` `Readonly` **basePath**: `string`

#### Defined in

[DOM/DomFrame.ts:8](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L8)

___

### current

• `Private` `Optional` **current**: `string`

#### Defined in

[DOM/DomFrame.ts:9](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L9)

___

### element

• `Private` `Readonly` **element**: `HTMLElement`

#### Defined in

[DOM/DomFrame.ts:7](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L7)

___

### requestOptions

• `Private` **requestOptions**: `RequestInit`

Options to be used at the fetch request.

#### Defined in

[DOM/DomFrame.ts:14](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L14)

## Methods

### addEventListener

▸ **addEventListener**(`type`, `listener`, `options?`): `void`

Appends an event listener for events whose type attribute value is type. The callback argument sets the callback that will be invoked when the event is dispatched.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | `string` | - |
| `listener` | `EventListenerOrEventListenerObject` | - |
| `options` | `boolean` \| `AddEventListenerOptions` | sets listener-specific options. For compatibility this can be a 'boolean', in which case the method behaves exactly as if the value was specified as options's capture. |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:167](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L167)

___

### animate

▸ **animate**(`keyframes`, `options?`): `Animation`

Shortcut method which creates a new Animation, applies it to the element, then plays the animation.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyframes` | ``null`` \| `Keyframe`[] \| `PropertyIndexedKeyframes` | Either an `Array` of `Keyframe` objects, or a `PropertyIndexedKeyframes` object whose property are arrays of values to iterate over. See [Keyframe Formats](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Keyframe_Formats) for more details. |
| `options?` | `number` \| `KeyframeAnimationOptions` | Either an `number` representing the animation's duration (in milliseconds), or an `KeyframeAnimationOptions` object containing one or more timing properties. |

#### Returns

`Animation`

the created Animation object instance.

#### Defined in

[DOM/DomFrame.ts:149](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L149)

___

### clear

▸ **clear**(): `void`

Clear the frames content.

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:109](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L109)

___

### getAnimations

▸ **getAnimations**(): `Animation`[]

#### Returns

`Animation`[]

an `Array` of all `Animation` objects currently in effect whose target elements are descendants of the document. This `Array` includes CSS Animations, CSS Transitions, and Web Animations.

#### Defined in

[DOM/DomFrame.ts:159](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L159)

___

### getBoundingClientRect

▸ **getBoundingClientRect**(): `DOMRect`

Returns a `DOMRect` object providing information about the size of an element and its position relative to the viewport.

#### Returns

`DOMRect`

#### Defined in

[DOM/DomFrame.ts:125](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L125)

___

### getClassList

▸ **getClassList**(): `DOMTokenList`

Allows for manipulation of element's class content attribute as a set of whitespace-separated tokens through a `DOMTokenList` object.

#### Returns

`DOMTokenList`

#### Defined in

[DOM/DomFrame.ts:189](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L189)

___

### getClientRects

▸ **getClientRects**(): `DOMRectList`

Returns a collection of `DOMRect` objects (`DOMRectList`) that indicate the bounding rectangles for each CSS border box in a client.

#### Returns

`DOMRectList`

#### Defined in

[DOM/DomFrame.ts:132](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L132)

___

### getHtmlRef

▸ **getHtmlRef**(): `HTMLElement`

Returns a reference to the `HTMLElement` that is controlled by this `DomFrame`

#### Returns

`HTMLElement`

#### Defined in

[DOM/DomFrame.ts:139](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L139)

___

### getRequestOptions

▸ **getRequestOptions**(): `RequestInit`

returns a copy of the request options used for components and subpages

#### Returns

`RequestInit`

#### Defined in

[DOM/DomFrame.ts:45](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L45)

___

### getStyle

▸ **getStyle**(): `CSSStyleDeclaration`

Returns the `CSSStyleDeclaration`of the HTMLElement this `DomFrame` is controlling.

#### Returns

`CSSStyleDeclaration`

#### Defined in

[DOM/DomFrame.ts:182](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L182)

___

### inject

▸ **inject**(`content`): `Promise`<`boolean`\>

Gets the content at the specified path on the server and injects it into the Frame. Returns `true` if successful, `false` if not.

#### Parameters

| Name | Type |
| :------ | :------ |
| `content` | `string` |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[DOM/DomFrame.ts:52](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L52)

___

### overwrite

▸ **overwrite**(`innerHTML`): `void`

Set the `innerHTML` as string manually
>⚠️ Do not call this method with unfiltered user input!

#### Parameters

| Name | Type |
| :------ | :------ |
| `innerHTML` | `string` |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:102](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L102)

___

### scrollIntoView

▸ **scrollIntoView**(`arg?`): `void`

Scrolls the element's parent container to make shure that the element on which this method is called is visible to the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `arg?` | `boolean` \| `ScrollIntoViewOptions` |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:117](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L117)

___

### setRequestOptions

▸ **setRequestOptions**(`newOptions`): `void`

Sets the options to be used at the fetch request.

for security reasons the `mode` will always be `"same-origin"`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newOptions` | `RequestInit` |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:38](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/DomFrame.ts#L38)
