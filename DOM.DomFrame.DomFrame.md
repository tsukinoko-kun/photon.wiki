[@frank-mayer/photon](../wiki/Home) / [Exports](../wiki/modules) / [DOM/DomFrame](../wiki/DOM.DomFrame) / DomFrame

# Class: DomFrame

[DOM/DomFrame](../wiki/DOM.DomFrame).DomFrame

Inject code from another html-file into a existing HTMLElement.

## Table of contents

### Constructors

- [constructor](../wiki/DOM.DomFrame.DomFrame#constructor)

### Properties

- [basePath](../wiki/DOM.DomFrame.DomFrame#basepath)
- [current](../wiki/DOM.DomFrame.DomFrame#current)
- [element](../wiki/DOM.DomFrame.DomFrame#element)
- [requestOptions](../wiki/DOM.DomFrame.DomFrame#requestoptions)

### Methods

- [addEventListener](../wiki/DOM.DomFrame.DomFrame#addeventlistener)
- [animate](../wiki/DOM.DomFrame.DomFrame#animate)
- [clear](../wiki/DOM.DomFrame.DomFrame#clear)
- [getAnimations](../wiki/DOM.DomFrame.DomFrame#getanimations)
- [getBoundingClientRect](../wiki/DOM.DomFrame.DomFrame#getboundingclientrect)
- [getClassList](../wiki/DOM.DomFrame.DomFrame#getclasslist)
- [getClientRects](../wiki/DOM.DomFrame.DomFrame#getclientrects)
- [getHtmlRef](../wiki/DOM.DomFrame.DomFrame#gethtmlref)
- [getStyle](../wiki/DOM.DomFrame.DomFrame#getstyle)
- [inject](../wiki/DOM.DomFrame.DomFrame#inject)
- [overwrite](../wiki/DOM.DomFrame.DomFrame#overwrite)
- [scrollIntoView](../wiki/DOM.DomFrame.DomFrame#scrollintoview)
- [setRequestOptions](../wiki/DOM.DomFrame.DomFrame#setrequestoptions)

## Constructors

### constructor

• **new DomFrame**(`selector`, `basePath?`)

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `selector` | `string` | `undefined` | DOM query selector for the target Element |
| `basePath` | `string` | `"/"` | the root location used to resolve the requested files |

#### Defined in

[src/DOM/DomFrame.ts:20](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L20)

## Properties

### basePath

• `Private` `Readonly` **basePath**: `string`

#### Defined in

[src/DOM/DomFrame.ts:9](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L9)

___

### current

• `Private` `Optional` **current**: `string`

#### Defined in

[src/DOM/DomFrame.ts:10](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L10)

___

### element

• `Private` `Readonly` **element**: `HTMLElement`

#### Defined in

[src/DOM/DomFrame.ts:8](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L8)

___

### requestOptions

• `Private` **requestOptions**: `RequestInit`

#### Defined in

[src/DOM/DomFrame.ts:11](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L11)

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

[src/DOM/DomFrame.ts:167](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L167)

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

[src/DOM/DomFrame.ts:149](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L149)

___

### clear

▸ **clear**(): `void`

Clear the frames content.

#### Returns

`void`

#### Defined in

[src/DOM/DomFrame.ts:109](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L109)

___

### getAnimations

▸ **getAnimations**(): `Animation`[]

#### Returns

`Animation`[]

an array of all Animation objects currently in effect whose target elements are descendants of the document. This array includes CSS Animations, CSS Transitions, and Web Animations.

#### Defined in

[src/DOM/DomFrame.ts:159](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L159)

___

### getBoundingClientRect

▸ **getBoundingClientRect**(): `DOMRect`

Returns a DOMRect object providing information about the size of an element and its position relative to the viewport.

#### Returns

`DOMRect`

#### Defined in

[src/DOM/DomFrame.ts:125](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L125)

___

### getClassList

▸ **getClassList**(): `DOMTokenList`

Allows for manipulation of element's class content attribute as a set of whitespace-separated tokens through a DOMTokenList object.

#### Returns

`DOMTokenList`

#### Defined in

[src/DOM/DomFrame.ts:185](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L185)

___

### getClientRects

▸ **getClientRects**(): `DOMRectList`

Returns a collection of DOMRect objects that indicate the bounding rectangles for each CSS border box in a client.

#### Returns

`DOMRectList`

#### Defined in

[src/DOM/DomFrame.ts:132](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L132)

___

### getHtmlRef

▸ **getHtmlRef**(): `HTMLElement`

Returns a reference to the HTMLElement

#### Returns

`HTMLElement`

#### Defined in

[src/DOM/DomFrame.ts:139](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L139)

___

### getStyle

▸ **getStyle**(): `CSSStyleDeclaration`

CSSStyleDeclaration

#### Returns

`CSSStyleDeclaration`

#### Defined in

[src/DOM/DomFrame.ts:178](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L178)

___

### inject

▸ **inject**(`content`): `Promise`<`boolean`\>

Gets the content at the specified url and injects it into the Frame. Returns true if successful, false if not.

#### Parameters

| Name | Type |
| :------ | :------ |
| `content` | `string` \| `HTMLElement`[] |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[src/DOM/DomFrame.ts:39](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L39)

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

[src/DOM/DomFrame.ts:102](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L102)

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

[src/DOM/DomFrame.ts:117](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L117)

___

### setRequestOptions

▸ **setRequestOptions**(`newOptions`): `void`

Options to be used at the fetch request.

#### Parameters

| Name | Type |
| :------ | :------ |
| `newOptions` | `RequestInit` |

#### Returns

`void`

#### Defined in

[src/DOM/DomFrame.ts:32](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/DomFrame.ts#L32)
