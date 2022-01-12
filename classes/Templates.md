[@frank-mayer/photon](./README) / [Exports](./modules) / Templates

# Class: Templates

**`static`** Class to controll template access.

Templates are stored in /templates/ as html-files.

You can specify the Template using the "src" attribute.

**Variables**

Variables are specified as xml nodes.

**Example**

``` html
<!-- /templates/button.html -->
<div class="{{$var2}}">I am a <i>{{$var1}}</i> <b>{{$var2}}</b> button template! {{new Date().toLocaleDateString()}}</div>
```

``` html
<!-- /index.html -->
<template src="button">
  <var1>very</var1>
  <var2>cool</var2>
</template>
```

``` html
<!-- what /index.html will render -->
<div class="cool">I am a <i>very</i> <b>cool</b> button template! 11.1.2022</div>
```

No additional setup required!

Recursive templates are possible.

## Table of contents

### Constructors

- [constructor](Templates#constructor)

### Properties

- [templateLibrary](Templates#templatelibrary)

### Methods

- [location](Templates#location)
- [resolveTemplates](Templates#resolvetemplates)

## Constructors

### constructor

• `Private` **new Templates**()

#### Defined in

[DOM/Templates.ts:39](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Templates.ts#L39)

## Properties

### templateLibrary

▪ `Static` `Private` `Readonly` **templateLibrary**: `Map`<`string`, `TemplateFactory`\>

#### Defined in

[DOM/Templates.ts:48](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Templates.ts#L48)

## Methods

### location

▸ `Static` **location**(`template`): `String`

Method to resolve a templates location.

#### Parameters

| Name | Type |
| :------ | :------ |
| `template` | `string` |

#### Returns

`String`

#### Defined in

[DOM/Templates.ts:44](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Templates.ts#L44)

___

### resolveTemplates

▸ `Static` **resolveTemplates**(`root?`): `Promise`<`void`\>

Resolves the templates asynchronously and recursively.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `root` | `HTMLElement` \| `ShadowRoot` | Target HTMLElement. |

#### Returns

`Promise`<`void`\>

#### Defined in

[DOM/Templates.ts:54](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Templates.ts#L54)
