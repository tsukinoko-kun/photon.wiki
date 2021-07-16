[@frank-mayer/photon](../wiki/Home) / [Exports](../wiki/modules) / [DOM/ComponentFactory](../wiki/DOM.ComponentFactory) / ComponentFactory

# Class: ComponentFactory

[DOM/ComponentFactory](../wiki/DOM.ComponentFactory).ComponentFactory

Stores information about components to simplify the resolving.

## Table of contents

### Constructors

- [constructor](../wiki/DOM.ComponentFactory.ComponentFactory#constructor)

### Properties

- [code](../wiki/DOM.ComponentFactory.ComponentFactory#code)

### Methods

- [resolve](../wiki/DOM.ComponentFactory.ComponentFactory#resolve)
- [new](../wiki/DOM.ComponentFactory.ComponentFactory#new)

## Constructors

### constructor

• `Private` **new ComponentFactory**(`code`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `code` | `string` |

#### Defined in

[src/DOM/ComponentFactory.ts:51](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/ComponentFactory.ts#L51)

## Properties

### code

• `Private` `Readonly` **code**: `string`

#### Defined in

[src/DOM/ComponentFactory.ts:7](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/ComponentFactory.ts#L7)

## Methods

### resolve

▸ **resolve**(`componentEl`): [`ComponentFactory`](../wiki/DOM.ComponentFactory.ComponentFactory)

#### Parameters

| Name | Type |
| :------ | :------ |
| `componentEl` | [`HTMLComponentElement`](../wiki/DOM.ComponentFactory.HTMLComponentElement) |

#### Returns

[`ComponentFactory`](../wiki/DOM.ComponentFactory.ComponentFactory)

#### Defined in

[src/DOM/ComponentFactory.ts:9](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/ComponentFactory.ts#L9)

___

### new

▸ `Static` **new**(`location`): `Promise`<[`ComponentFactory`](../wiki/DOM.ComponentFactory.ComponentFactory)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | `string` |

#### Returns

`Promise`<[`ComponentFactory`](../wiki/DOM.ComponentFactory.ComponentFactory)\>

#### Defined in

[src/DOM/ComponentFactory.ts:55](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/ComponentFactory.ts#L55)
