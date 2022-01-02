[@frank-mayer/photon](./README) / [Exports](./modules) / DomFrame

# Class: DomFrame

Inject code from another html-file into an existing HTMLElement.

## Table of contents

### Constructors

- [constructor](DomFrame#constructor)

### Properties

- [basePath](DomFrame#basepath)
- [element](DomFrame#element)
- [permaCache](DomFrame#permacache)
- [requestOptions](DomFrame#requestoptions)

### Methods

- [addEventListener](DomFrame#addeventlistener)
- [animate](DomFrame#animate)
- [clear](DomFrame#clear)
- [getAnimations](DomFrame#getanimations)
- [getBoundingClientRect](DomFrame#getboundingclientrect)
- [getClassList](DomFrame#getclasslist)
- [getClientRects](DomFrame#getclientrects)
- [getHtmlRef](DomFrame#gethtmlref)
- [getRequestOptions](DomFrame#getrequestoptions)
- [getStyle](DomFrame#getstyle)
- [inject](DomFrame#inject)
- [overwrite](DomFrame#overwrite)
- [preload](DomFrame#preload)
- [scrollIntoView](DomFrame#scrollintoview)
- [setRequestOptions](DomFrame#setrequestoptions)

## Constructors

### constructor

• **new DomFrame**(`selector`, `basePath?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `selector` | `string` | DOM query selector for the target Element |
| `basePath` | `string` | the root location used to resolve the requested files (default is server root) |

#### Defined in

[DOM/DomFrame.ts:23](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L23)

## Properties

### basePath

• `Private` `Readonly` **basePath**: `string`

#### Defined in

[DOM/DomFrame.ts:8](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L8)

___

### element

• `Private` `Readonly` **element**: `HTMLElement`

#### Defined in

[DOM/DomFrame.ts:7](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L7)

___

### permaCache

• `Protected` `Readonly` **permaCache**: `Map`<`string`, `string`\>

#### Defined in

[DOM/DomFrame.ts:48](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L48)

___

### requestOptions

• `Private` **requestOptions**: `RequestInit`

Options to be used at the fetch request.

#### Defined in

[DOM/DomFrame.ts:13](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L13)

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

[DOM/DomFrame.ts:186](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L186)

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

[DOM/DomFrame.ts:168](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L168)

___

### clear

▸ **clear**(): `void`

Clear the frames content.

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:129](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L129)

___

### getAnimations

▸ **getAnimations**(): `Animation`[]

#### Returns

`Animation`[]

an `Array` of all `Animation` objects currently in effect whose target elements are descendants of the document. This `Array` includes CSS Animations, CSS Transitions, and Web Animations.

#### Defined in

[DOM/DomFrame.ts:178](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L178)

___

### getBoundingClientRect

▸ **getBoundingClientRect**(): `DOMRect`

Returns a `DOMRect` object providing information about the size of an element and its position relative to the viewport.

#### Returns

`DOMRect`

#### Defined in

[DOM/DomFrame.ts:144](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L144)

___

### getClassList

▸ **getClassList**(): `DOMTokenList`

Allows for manipulation of element's class content attribute as a set of whitespace-separated tokens through a `DOMTokenList` object.

#### Returns

`DOMTokenList`

#### Defined in

[DOM/DomFrame.ts:208](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L208)

___

### getClientRects

▸ **getClientRects**(): `DOMRectList`

Returns a collection of `DOMRect` objects (`DOMRectList`) that indicate the bounding rectangles for each CSS border box in a client.

#### Returns

`DOMRectList`

#### Defined in

[DOM/DomFrame.ts:151](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L151)

___

### getHtmlRef

▸ **getHtmlRef**(): `HTMLElement`

Returns a reference to the `HTMLElement` that is controlled by this `DomFrame`

#### Returns

`HTMLElement`

#### Defined in

[DOM/DomFrame.ts:158](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L158)

___

### getRequestOptions

▸ **getRequestOptions**(): `RequestInit`

returns a copy of the request options used for components and subpages

#### Returns

`RequestInit`

#### Defined in

[DOM/DomFrame.ts:44](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L44)

___

### getStyle

▸ **getStyle**(): `CSSStyleDeclaration`

Returns the `CSSStyleDeclaration`of the HTMLElement this `DomFrame` is controlling.

#### Returns

`CSSStyleDeclaration`

#### Defined in

[DOM/DomFrame.ts:201](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L201)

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

[DOM/DomFrame.ts:74](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L74)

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

[DOM/DomFrame.ts:122](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L122)

___

### preload

▸ **preload**(`content`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `content` | `string` |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:50](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L50)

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

[DOM/DomFrame.ts:136](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L136)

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

[DOM/DomFrame.ts:37](https://github.com/Frank-Mayer/photon/blob/5fbd3ca/DOM/DomFrame.ts#L37)
