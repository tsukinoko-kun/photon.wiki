[@frank-mayer/photon](./README) / [Exports](./modules) / RouterEvent

# Class: RouterEvent<V\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `V` | extends `any``undefined` |

## Table of contents

### Constructors

- [constructor](RouterEvent#constructor)

### Properties

- [AT_TARGET](RouterEvent#at_target)
- [BUBBLING_PHASE](RouterEvent#bubbling_phase)
- [CAPTURING_PHASE](RouterEvent#capturing_phase)
- [NONE](RouterEvent#none)
- [_defaultPrevented](RouterEvent#_defaultprevented)
- [cancel](RouterEvent#cancel)
- [cancelable](RouterEvent#cancelable)
- [composed](RouterEvent#composed)
- [currentTarget](RouterEvent#currenttarget)
- [eventPhase](RouterEvent#eventphase)
- [isTrusted](RouterEvent#istrusted)
- [originalEvent](RouterEvent#originalevent)
- [target](RouterEvent#target)
- [timeStamp](RouterEvent#timestamp)
- [type](RouterEvent#type)
- [value](RouterEvent#value)

### Accessors

- [defaultPrevented](RouterEvent#defaultprevented)

### Methods

- [composedPath](RouterEvent#composedpath)
- [preventDefault](RouterEvent#preventdefault)
- [stopImmediatePropagation](RouterEvent#stopimmediatepropagation)
- [stopPropagation](RouterEvent#stoppropagation)

## Constructors

### constructor

• **new RouterEvent**<`V`\>(`router`, `cancelable`, `isTrusted`, `type`, `value`, `originalEvent?`, `cancel?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `V` | extends `unknown``undefined` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `router` | [`Router`](Router) |
| `cancelable` | `boolean` |
| `isTrusted` | `boolean` |
| `type` | keyof [`RouterEventMap`](./RouterEventMap) |
| `value` | `V` |
| `originalEvent?` | `Event` |
| `cancel?` | `Function` |

#### Defined in

[DOM/Router.ts:485](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L485)

## Properties

### AT\_TARGET

• `Readonly` **AT\_TARGET**: [`atTarget`](./RouterEventPhase#attarget)

#### Defined in

[DOM/Router.ts:608](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L608)

___

### BUBBLING\_PHASE

• `Readonly` **BUBBLING\_PHASE**: [`bubblingPhase`](./RouterEventPhase#bubblingphase)

#### Defined in

[DOM/Router.ts:609](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L609)

___

### CAPTURING\_PHASE

• `Readonly` **CAPTURING\_PHASE**: [`capturingPhase`](./RouterEventPhase#capturingphase)

#### Defined in

[DOM/Router.ts:610](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L610)

___

### NONE

• `Readonly` **NONE**: [`none`](./RouterEventPhase#none)

#### Defined in

[DOM/Router.ts:611](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L611)

___

### \_defaultPrevented

• `Private` **\_defaultPrevented**: `boolean` = `false`

#### Defined in

[DOM/Router.ts:526](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L526)

___

### cancel

• **cancel**: `undefined` \| `Function`

#### Defined in

[DOM/Router.ts:484](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L484)

___

### cancelable

• `Readonly` **cancelable**: `boolean`

Returns true or false depending on how event was initialized. Its return value does not always carry meaning, but true can indicate that part of the operation during which event was dispatched, can be canceled by invoking the preventDefault() method.

#### Defined in

[DOM/Router.ts:514](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L514)

___

### composed

• `Readonly` **composed**: `boolean`

Returns true or false depending on how event was initialized. True if event invokes listeners past a ShadowRoot node that is the root of its target, and false otherwise.

#### Defined in

[DOM/Router.ts:519](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L519)

___

### currentTarget

• `Readonly` **currentTarget**: [`Router`](Router)

Returns the object whose event listener's callback is currently being invoked.

#### Defined in

[DOM/Router.ts:524](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L524)

___

### eventPhase

• `Readonly` **eventPhase**: `number`

Returns the event's phase, which is one of NONE, CAPTURING_PHASE, AT_TARGET, and BUBBLING_PHASE.

#### Defined in

[DOM/Router.ts:542](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L542)

___

### isTrusted

• `Readonly` **isTrusted**: `boolean`

Returns true if event was dispatched by the user agent, and false otherwise.

#### Defined in

[DOM/Router.ts:547](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L547)

___

### originalEvent

• `Optional` **originalEvent**: `Event`

#### Defined in

[DOM/Router.ts:509](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L509)

___

### target

• `Readonly` **target**: [`Router`](Router)

Returns the object to which event is dispatched (its target).

#### Defined in

[DOM/Router.ts:552](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L552)

___

### timeStamp

• `Readonly` **timeStamp**: `number`

Returns the event's timestamp as the number of milliseconds measured relative to the time origin.

#### Defined in

[DOM/Router.ts:557](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L557)

___

### type

• `Readonly` **type**: keyof [`RouterEventMap`](./RouterEventMap)

Returns the type of event, e.g. "click", "hashchange", or "submit".

#### Defined in

[DOM/Router.ts:562](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L562)

___

### value

• `Readonly` **value**: `V`

#### Defined in

[DOM/Router.ts:507](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L507)

## Accessors

### defaultPrevented

• `get` **defaultPrevented**(): `boolean`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

#### Returns

`boolean`

#### Defined in

[DOM/Router.ts:531](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L531)

• `set` **defaultPrevented**(`v`): `void`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

#### Parameters

| Name | Type |
| :------ | :------ |
| `v` | `boolean` |

#### Returns

`void`

#### Defined in

[DOM/Router.ts:535](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L535)

## Methods

### composedPath

▸ **composedPath**(): `EventTarget`[]

Returns the invocation target objects of event's path (objects on which listeners will be invoked), except for any nodes in shadow trees of which the shadow root's mode is "closed" that are not reachable from event's currentTarget.

#### Returns

`EventTarget`[]

#### Defined in

[DOM/Router.ts:567](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L567)

___

### preventDefault

▸ **preventDefault**(): `void`

If invoked when the cancelable attribute value is true, and while executing a listener for the event with passive set to false, signals to the operation that caused event to be dispatched that it needs to be canceled.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:578](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L578)

___

### stopImmediatePropagation

▸ **stopImmediatePropagation**(): `void`

Invoking this method prevents event from reaching any registered event listeners after the current one finishes running and, when dispatched in a tree, also prevents event from reaching any other objects.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:594](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L594)

___

### stopPropagation

▸ **stopPropagation**(): `void`

When dispatched in a tree, invoking this method prevents event from reaching any objects other than the current object.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:603](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Router.ts#L603)
