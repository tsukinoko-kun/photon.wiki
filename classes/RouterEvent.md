[@frank-mayer/photon](../README) / [Exports](../modules) / RouterEvent

# Class: RouterEvent<V\>

## Type parameters

| Name |
| :------ |
| `V` |

## Table of contents

### Constructors

- [constructor](RouterEvent#constructor)

### Properties

- [AT_TARGET](RouterEvent#at_target)
- [BUBBLING_PHASE](RouterEvent#bubbling_phase)
- [CAPTURING_PHASE](RouterEvent#capturing_phase)
- [NONE](RouterEvent#none)
- [_defaultPrevented](RouterEvent#_defaultprevented)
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

• **new RouterEvent**<`V`\>(`router`, `cancelable`, `isTrusted`, `type`, `value`, `originalEvent?`)

#### Type parameters

| Name |
| :------ |
| `V` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `router` | [`Router`](Router) |
| `cancelable` | `boolean` |
| `isTrusted` | `boolean` |
| `type` | ``"injected"`` |
| `value` | `V` |
| `originalEvent?` | `Event` |

#### Defined in

[DOM/Router.ts:456](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L456)

## Properties

### AT\_TARGET

• `Readonly` **AT\_TARGET**: [`atTarget`](../enums/RouterEventPhase#attarget)

#### Defined in

[DOM/Router.ts:557](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L557)

___

### BUBBLING\_PHASE

• `Readonly` **BUBBLING\_PHASE**: [`bubblingPhase`](../enums/RouterEventPhase#bubblingphase)

#### Defined in

[DOM/Router.ts:558](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L558)

___

### CAPTURING\_PHASE

• `Readonly` **CAPTURING\_PHASE**: [`capturingPhase`](../enums/RouterEventPhase#capturingphase)

#### Defined in

[DOM/Router.ts:559](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L559)

___

### NONE

• `Readonly` **NONE**: [`none`](../enums/RouterEventPhase#none)

#### Defined in

[DOM/Router.ts:560](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L560)

___

### \_defaultPrevented

• `Private` **\_defaultPrevented**: `boolean` = `false`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

#### Defined in

[DOM/Router.ts:497](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L497)

___

### cancelable

• `Readonly` **cancelable**: `boolean`

Returns true or false depending on how event was initialized. Its return value does not always carry meaning, but true can indicate that part of the operation during which event was dispatched, can be canceled by invoking the preventDefault() method.

#### Defined in

[DOM/Router.ts:483](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L483)

___

### composed

• `Readonly` **composed**: `boolean`

Returns true or false depending on how event was initialized. True if event invokes listeners past a ShadowRoot node that is the root of its target, and false otherwise.

#### Defined in

[DOM/Router.ts:488](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L488)

___

### currentTarget

• `Readonly` **currentTarget**: [`Router`](Router)

Returns the object whose event listener's callback is currently being invoked.

#### Defined in

[DOM/Router.ts:492](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L492)

___

### eventPhase

• `Readonly` **eventPhase**: `number`

Returns the event's phase, which is one of NONE, CAPTURING_PHASE, AT_TARGET, and BUBBLING_PHASE.

#### Defined in

[DOM/Router.ts:508](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L508)

___

### isTrusted

• `Readonly` **isTrusted**: `boolean`

Returns true if event was dispatched by the user agent, and false otherwise.

#### Defined in

[DOM/Router.ts:512](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L512)

___

### originalEvent

• `Optional` **originalEvent**: `Event`

#### Defined in

[DOM/Router.ts:478](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L478)

___

### target

• `Readonly` **target**: [`Router`](Router)

Returns the object to which event is dispatched (its target).

#### Defined in

[DOM/Router.ts:516](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L516)

___

### timeStamp

• `Readonly` **timeStamp**: `number`

Returns the event's timestamp as the number of milliseconds measured relative to the time origin.

#### Defined in

[DOM/Router.ts:520](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L520)

___

### type

• `Readonly` **type**: ``"injected"``

Returns the type of event, e.g. "click", "hashchange", or "submit".

#### Defined in

[DOM/Router.ts:524](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L524)

___

### value

• `Readonly` **value**: `V`

#### Defined in

[DOM/Router.ts:476](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L476)

## Accessors

### defaultPrevented

• `get` **defaultPrevented**(): `boolean`

#### Returns

`boolean`

#### Defined in

[DOM/Router.ts:498](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L498)

• `set` **defaultPrevented**(`v`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `v` | `boolean` |

#### Returns

`void`

#### Defined in

[DOM/Router.ts:501](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L501)

## Methods

### composedPath

▸ **composedPath**(): `EventTarget`[]

Returns the invocation target objects of event's path (objects on which listeners will be invoked), except for any nodes in shadow trees of which the shadow root's mode is "closed" that are not reachable from event's currentTarget.

#### Returns

`EventTarget`[]

#### Defined in

[DOM/Router.ts:528](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L528)

___

### preventDefault

▸ **preventDefault**(): `void`

If invoked when the cancelable attribute value is true, and while executing a listener for the event with passive set to false, signals to the operation that caused event to be dispatched that it needs to be canceled.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:538](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L538)

___

### stopImmediatePropagation

▸ **stopImmediatePropagation**(): `void`

Invoking this method prevents event from reaching any registered event listeners after the current one finishes running and, when dispatched in a tree, also prevents event from reaching any other objects.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:544](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L544)

___

### stopPropagation

▸ **stopPropagation**(): `void`

When dispatched in a tree, invoking this method prevents event from reaching any objects other than the current object.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:552](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L552)
