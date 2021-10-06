[@frank-mayer/photon](../README.md) / [Exports](../modules.md) / MultiLanguageRouterOptions

# Interface: MultiLanguageRouterOptions

Options for the `MultiLanguageRouter` constructor

## Hierarchy

- [`RouterOptions`](RouterOptions.md)

  ↳ **`MultiLanguageRouterOptions`**

## Table of contents

### Properties

- [defaultLanguage](MultiLanguageRouterOptions.md#defaultlanguage)
- [ext](MultiLanguageRouterOptions.md#ext)
- [fallbackSite](MultiLanguageRouterOptions.md#fallbacksite)
- [frame](MultiLanguageRouterOptions.md#frame)
- [homeAsEmpty](MultiLanguageRouterOptions.md#homeasempty)
- [homeSite](MultiLanguageRouterOptions.md#homesite)
- [languages](MultiLanguageRouterOptions.md#languages)
- [siteNameClassPushElement](MultiLanguageRouterOptions.md#sitenameclasspushelement)
- [sitemap](MultiLanguageRouterOptions.md#sitemap)

### Methods

- [setWindowTitle](MultiLanguageRouterOptions.md#setwindowtitle)

## Properties

### defaultLanguage

• **defaultLanguage**: [`language`](../modules.md#language)

Fallback language if auto detection failed

#### Defined in

[DOM/MultiLanguageRouter.ts:200](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/MultiLanguageRouter.ts#L200)

___

### ext

• `Optional` **ext**: ``"html"`` \| ``"htm"`` \| ``"xht"`` \| ``"xhtml"`` \| ``"sgml"`` \| ``"php"`` \| ``"xml"``

File extension, default is html

#### Inherited from

[RouterOptions](RouterOptions.md).[ext](RouterOptions.md#ext)

#### Defined in

[DOM/Router.ts:33](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L33)

___

### fallbackSite

• `Optional` **fallbackSite**: `string`

404 page, default is value of `homeSite`.

#### Inherited from

[RouterOptions](RouterOptions.md).[fallbackSite](RouterOptions.md#fallbacksite)

#### Defined in

[DOM/Router.ts:27](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L27)

___

### frame

• **frame**: [`DomFrame`](../classes/DomFrame.md)

`photon.DomFrame` to inject the page.

#### Inherited from

[RouterOptions](RouterOptions.md).[frame](RouterOptions.md#frame)

#### Defined in

[DOM/Router.ts:19](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L19)

___

### homeAsEmpty

• `Optional` **homeAsEmpty**: `boolean`

Set this to `true` if you want the home page to be displayed as website root, `false` if not (default is `true`)

#### Inherited from

[RouterOptions](RouterOptions.md).[homeAsEmpty](RouterOptions.md#homeasempty)

#### Defined in

[DOM/Router.ts:25](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L25)

___

### homeSite

• `Optional` **homeSite**: `string`

Home page (default is `"home"`).

#### Inherited from

[RouterOptions](RouterOptions.md).[homeSite](RouterOptions.md#homesite)

#### Defined in

[DOM/Router.ts:23](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L23)

___

### languages

• **languages**: `Set`<[`language`](../modules.md#language)\>

`Set` of the supported languages

#### Defined in

[DOM/MultiLanguageRouter.ts:198](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/MultiLanguageRouter.ts#L198)

___

### siteNameClassPushElement

• `Optional` **siteNameClassPushElement**: `HTMLElement`

The `HTMLElement` to push the current page title as class (default is `document.body`).

#### Inherited from

[RouterOptions](RouterOptions.md).[siteNameClassPushElement](RouterOptions.md#sitenameclasspushelement)

#### Defined in

[DOM/Router.ts:29](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L29)

___

### sitemap

• **sitemap**: `Set`<`string`\>

Set of all available subpages

#### Inherited from

[RouterOptions](RouterOptions.md).[sitemap](RouterOptions.md#sitemap)

#### Defined in

[DOM/Router.ts:21](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L21)

## Methods

### setWindowTitle

▸ `Optional` **setWindowTitle**(`newPage`): `string`

If the title of the tab should be updated with the subpage, put a function in here that returns the title.

#### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

#### Returns

`string`

#### Inherited from

[RouterOptions](RouterOptions.md).[setWindowTitle](RouterOptions.md#setwindowtitle)

#### Defined in

[DOM/Router.ts:31](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L31)
