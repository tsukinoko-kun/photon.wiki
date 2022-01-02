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

[DOM/Router.ts:481](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L481)

## Properties

### AT\_TARGET

• `Readonly` **AT\_TARGET**: [`atTarget`](./RouterEventPhase#attarget)

#### Defined in

[DOM/Router.ts:604](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L604)

___

### BUBBLING\_PHASE

• `Readonly` **BUBBLING\_PHASE**: [`bubblingPhase`](./RouterEventPhase#bubblingphase)

#### Defined in

[DOM/Router.ts:605](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L605)

___

### CAPTURING\_PHASE

• `Readonly` **CAPTURING\_PHASE**: [`capturingPhase`](./RouterEventPhase#capturingphase)

#### Defined in

[DOM/Router.ts:606](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L606)

___

### NONE

• `Readonly` **NONE**: [`none`](./RouterEventPhase#none)

#### Defined in

[DOM/Router.ts:607](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L607)

___

### \_defaultPrevented

• `Private` **\_defaultPrevented**: `boolean` = `false`

#### Defined in

[DOM/Router.ts:522](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L522)

___

### cancel

• **cancel**: `undefined` \| `Function`

#### Defined in

[DOM/Router.ts:480](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L480)

___

### cancelable

• `Readonly` **cancelable**: `boolean`

Returns true or false depending on how event was initialized. Its return value does not always carry meaning, but true can indicate that part of the operation during which event was dispatched, can be canceled by invoking the preventDefault() method.

#### Defined in

[DOM/Router.ts:510](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L510)

___

### composed

• `Readonly` **composed**: `boolean`

Returns true or false depending on how event was initialized. True if event invokes listeners past a ShadowRoot node that is the root of its target, and false otherwise.

#### Defined in

[DOM/Router.ts:515](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L515)

___

### currentTarget

• `Readonly` **currentTarget**: [`Router`](Router)

Returns the object whose event listener's callback is currently being invoked.

#### Defined in

[DOM/Router.ts:520](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L520)

___

### eventPhase

• `Readonly` **eventPhase**: `number`

Returns the event's phase, which is one of NONE, CAPTURING_PHASE, AT_TARGET, and BUBBLING_PHASE.

#### Defined in

[DOM/Router.ts:538](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L538)

___

### isTrusted

• `Readonly` **isTrusted**: `boolean`

Returns true if event was dispatched by the user agent, and false otherwise.

#### Defined in

[DOM/Router.ts:543](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L543)

___

### originalEvent

• `Optional` **originalEvent**: `Event`

#### Defined in

[DOM/Router.ts:505](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L505)

___

### target

• `Readonly` **target**: [`Router`](Router)

Returns the object to which event is dispatched (its target).

#### Defined in

[DOM/Router.ts:548](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L548)

___

### timeStamp

• `Readonly` **timeStamp**: `number`

Returns the event's timestamp as the number of milliseconds measured relative to the time origin.

#### Defined in

[DOM/Router.ts:553](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L553)

___

### type

• `Readonly` **type**: keyof [`RouterEventMap`](./RouterEventMap)

Returns the type of event, e.g. "click", "hashchange", or "submit".

#### Defined in

[DOM/Router.ts:558](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L558)

___

### value

• `Readonly` **value**: `V`

#### Defined in

[DOM/Router.ts:503](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L503)

## Accessors

### defaultPrevented

• `get` **defaultPrevented**(): `boolean`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

#### Returns

`boolean`

#### Defined in

[DOM/Router.ts:527](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L527)

• `set` **defaultPrevented**(`v`): `void`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

#### Parameters

| Name | Type |
| :------ | :------ |
| `v` | `boolean` |

#### Returns

`void`

#### Defined in

[DOM/Router.ts:531](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L531)

## Methods

### composedPath

▸ **composedPath**(): `EventTarget`[]

Returns the invocation target objects of event's path (objects on which listeners will be invoked), except for any nodes in shadow trees of which the shadow root's mode is "closed" that are not reachable from event's currentTarget.

#### Returns

`EventTarget`[]

#### Defined in

[DOM/Router.ts:563](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L563)

___

### preventDefault

▸ **preventDefault**(): `void`

If invoked when the cancelable attribute value is true, and while executing a listener for the event with passive set to false, signals to the operation that caused event to be dispatched that it needs to be canceled.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:574](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L574)

___

### stopImmediatePropagation

▸ **stopImmediatePropagation**(): `void`

Invoking this method prevents event from reaching any registered event listeners after the current one finishes running and, when dispatched in a tree, also prevents event from reaching any other objects.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:590](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L590)

___

### stopPropagation

▸ **stopPropagation**(): `void`

When dispatched in a tree, invoking this method prevents event from reaching any objects other than the current object.

#### Returns

`void`

#### Defined in

[DOM/Router.ts:599](https://github.com/Frank-Mayer/photon/blob/f39ffa2/DOM/Router.ts#L599)
