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
| `basePath` | `string` | `"/"` | the root location used to resolve the requested files |

#### Defined in

[DOM/DomFrame.ts:20](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L20)

## Properties

### basePath

• `Private` `Readonly` **basePath**: `string`

#### Defined in

[DOM/DomFrame.ts:8](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L8)

___

### current

• `Private` `Optional` **current**: `string`

#### Defined in

[DOM/DomFrame.ts:9](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L9)

___

### element

• `Private` `Readonly` **element**: `HTMLElement`

#### Defined in

[DOM/DomFrame.ts:7](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L7)

___

### requestOptions

• `Private` **requestOptions**: `RequestInit`

#### Defined in

[DOM/DomFrame.ts:10](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L10)

## Methods

### addEventListener

▸ **addEventListener**(`type`, `listener`, `options?`): `void`

Appends an event listener for events whose type attribute value is type. The callback argument sets the callback that will be invoked when the event is dispatched.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | `string` | - |
| `listener` | `EventListenerOrEventListenerObject` | - |
| `options?` | `boolean` \| `AddEventListenerOptions` | sets listener-specific options. For compatibility this can be a boolean, in which case the method behaves exactly as if the value was specified as options's capture. |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:162](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L162)

___

### animate

▸ **animate**(`keyframes`, `options?`): `Animation`

Shortcut method which creates a new Animation, applies it to the element, then plays the animation.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyframes` | ``null`` \| `Keyframe`[] \| `PropertyIndexedKeyframes` | Either an array of keyframe objects, or a keyframe object whose property are arrays of values to iterate over. See Keyframe Formats for more details. |
| `options?` | `number` \| `KeyframeAnimationOptions` | Either an integer representing the animation's duration (in milliseconds), or an Object containing one or more timing properties |

#### Returns

`Animation`

the created Animation object instance.

#### Defined in

[DOM/DomFrame.ts:144](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L144)

___

### clear

▸ **clear**(): `void`

Clear the frames content.

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:104](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L104)

___

### getAnimations

▸ **getAnimations**(): `Animation`[]

#### Returns

`Animation`[]

an array of all Animation objects currently in effect whose target elements are descendants of the document. This array includes CSS Animations, CSS Transitions, and Web Animations.

#### Defined in

[DOM/DomFrame.ts:154](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L154)

___

### getBoundingClientRect

▸ **getBoundingClientRect**(): `DOMRect`

Returns a DOMRect object providing information about the size of an element and its position relative to the viewport.

#### Returns

`DOMRect`

#### Defined in

[DOM/DomFrame.ts:120](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L120)

___

### getClassList

▸ **getClassList**(): `DOMTokenList`

Allows for manipulation of element's class content attribute as a set of whitespace-separated tokens through a DOMTokenList object.

#### Returns

`DOMTokenList`

#### Defined in

[DOM/DomFrame.ts:180](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L180)

___

### getClientRects

▸ **getClientRects**(): `DOMRectList`

Returns a collection of DOMRect objects that indicate the bounding rectangles for each CSS border box in a client.

#### Returns

`DOMRectList`

#### Defined in

[DOM/DomFrame.ts:127](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L127)

___

### getHtmlRef

▸ **getHtmlRef**(): `HTMLElement`

Returns a reference to the HTMLElement

#### Returns

`HTMLElement`

#### Defined in

[DOM/DomFrame.ts:134](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L134)

___

### getRequestOptions

▸ **getRequestOptions**(): `RequestInit`

returns a copy of the request options used for components and subpages

#### Returns

`RequestInit`

#### Defined in

[DOM/DomFrame.ts:41](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L41)

___

### getStyle

▸ **getStyle**(): `CSSStyleDeclaration`

CSSStyleDeclaration

#### Returns

`CSSStyleDeclaration`

#### Defined in

[DOM/DomFrame.ts:173](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L173)

___

### inject

▸ **inject**(`content`): `Promise`<`boolean`\>

Gets the content at the specified url and injects it into the Frame. Returns true if successful, false if not.

#### Parameters

| Name | Type |
| :------ | :------ |
| `content` | `string` |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[DOM/DomFrame.ts:48](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L48)

___

### overwrite

▸ **overwrite**(`innerHTML`): `void`

Set the innerHTML as string manually

#### Parameters

| Name | Type |
| :------ | :------ |
| `innerHTML` | `string` |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:97](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L97)

___

### scrollIntoView

▸ **scrollIntoView**(`arg?`): `void`

Scrolls the element's parent container such that the element on which scrollIntoView() is called is visible to the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `arg?` | `boolean` \| `ScrollIntoViewOptions` |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:112](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L112)

___

### setRequestOptions

▸ **setRequestOptions**(`newOptions`): `void`

Options to be used at the fetch request.

mode will always be "same-origin"

#### Parameters

| Name | Type |
| :------ | :------ |
| `newOptions` | `RequestInit` |

#### Returns

`void`

#### Defined in

[DOM/DomFrame.ts:34](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/DomFrame.ts#L34)
