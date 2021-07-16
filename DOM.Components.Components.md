[@frank-mayer/photon](../wiki/Home) / [Exports](../wiki/modules) / [DOM/Components](../wiki/DOM.Components) / Components

# Class: Components

[DOM/Components](../wiki/DOM.Components).Components

**`static`** Class to controll component access.

Components are stored in /components/ as html-files.

You can specify the Component name using the "name" attribute.

__Variables__

Variables are specified as normal attributes, where the attribute name is the variable name and the attribute value becomes the variable value.

innerHTML will be parsed implicitly as content.

__Example__

``` html
<!-- /components/button.html -->
<div>I am a <i content="{var1}"></i> <i content="{content}"></i> button component!</div>
```

``` html
<!-- /index.html -->
<component name="button" var1="very" >cool</component>
```

``` html
<!-- what /index.html will render -->
<div>I am a <i>very</i> <i>cool</i> button component!</div>
```

No additional setup required!

Recursive components are possible.

## Table of contents

### Constructors

- [constructor](../wiki/DOM.Components.Components#constructor)

### Properties

- [componentLibrary](../wiki/DOM.Components.Components#componentlibrary)

### Methods

- [location](../wiki/DOM.Components.Components#location)
- [resolveComponents](../wiki/DOM.Components.Components#resolvecomponents)

## Constructors

### constructor

• `Private` **new Components**()

#### Defined in

[src/DOM/Components.ts:38](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/Components.ts#L38)

## Properties

### componentLibrary

▪ `Static` `Private` `Readonly` **componentLibrary**: `Map`<`string`, [`ComponentFactory`](../wiki/DOM.ComponentFactory.ComponentFactory)\>

#### Defined in

[src/DOM/Components.ts:47](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/Components.ts#L47)

## Methods

### location

▸ `Static` **location**(`component`): `string`

Function to resolve a components location.

#### Parameters

| Name | Type |
| :------ | :------ |
| `component` | `string` |

#### Returns

`string`

#### Defined in

[src/DOM/Components.ts:43](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/Components.ts#L43)

___

### resolveComponents

▸ `Static` **resolveComponents**(`root?`): `Promise`<`void`\>

Resolves the components asynchronously and recursively.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `root` | `HTMLElement` | Target HTMLElement. |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/DOM/Components.ts:56](https://github.com/Frank-Mayer/photon/blob/8269133/src/DOM/Components.ts#L56)
