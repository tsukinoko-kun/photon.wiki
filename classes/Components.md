[@frank-mayer/photon](./README) / [Exports](./modules) / Components

# Class: Components

**`static`** Class to controll component access.

Components are stored in /components/ as html-files.

You can specify the Component using the "template" attribute.

**Variables**

Variables are specified as normal attributes, where the attribute name is the variable name and the attribute value becomes the variable value.

`innerHTML` will be parsed implicitly as variable `content`.

**Example**

``` html
<!-- /components/button.html -->
<div>I am a <i content="{var1}"></i> <i content="{content}"></i> button component!</div>
```

``` html
<!-- /index.html -->
<component template="button" var1="very">cool</component>
```

``` html
<!-- what /index.html will render -->
<div>I am a <i>very</i> <i>cool</i> button component!</div>
```

No additional setup required!

Recursive components are possible.

## Table of contents

### Constructors

- [constructor](Components#constructor)

### Properties

- [componentLibrary](Components#componentlibrary)

### Methods

- [location](Components#location)
- [resolveComponents](Components#resolvecomponents)

## Constructors

### constructor

• `Private` **new Components**()

#### Defined in

[DOM/Components.ts:38](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Components.ts#L38)

## Properties

### componentLibrary

▪ `Static` `Private` `Readonly` **componentLibrary**: `Map`<`string`, `ComponentFactory`\>

#### Defined in

[DOM/Components.ts:47](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Components.ts#L47)

## Methods

### location

▸ `Static` **location**(`component`): `string`

Method to resolve a components location.

#### Parameters

| Name | Type |
| :------ | :------ |
| `component` | `string` |

#### Returns

`string`

#### Defined in

[DOM/Components.ts:43](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Components.ts#L43)

___

### resolveComponents

▸ `Static` **resolveComponents**(`root?`): `Promise`<`void`\>

Resolves the components asynchronously and recursively.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `root` | `HTMLElement` \| `ShadowRoot` | Target HTMLElement. |

#### Returns

`Promise`<`void`\>

#### Defined in

[DOM/Components.ts:56](https://github.com/Frank-Mayer/photon/blob/af7006f/DOM/Components.ts#L56)
