[@frank-mayer/photon](../README.md) / [Exports](../modules.md) / RouterOptions

# Interface: RouterOptions

Options for the [`Router`](https://github.com/Frank-Mayer/photon/wiki/Router) constructor

## Hierarchy

- **`RouterOptions`**

  ↳ [`MultiLanguageRouterOptions`](MultiLanguageRouterOptions.md)

## Table of contents

### Properties

- [ext](RouterOptions.md#ext)
- [fallbackSite](RouterOptions.md#fallbacksite)
- [frame](RouterOptions.md#frame)
- [homeAsEmpty](RouterOptions.md#homeasempty)
- [homeSite](RouterOptions.md#homesite)
- [siteNameClassPushElement](RouterOptions.md#sitenameclasspushelement)
- [sitemap](RouterOptions.md#sitemap)

### Methods

- [setWindowTitle](RouterOptions.md#setwindowtitle)

## Properties

### ext

• `Optional` **ext**: ``"html"`` \| ``"htm"`` \| ``"xht"`` \| ``"xhtml"`` \| ``"sgml"`` \| ``"php"`` \| ``"xml"``

File extension, default is html

#### Defined in

[DOM/Router.ts:33](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L33)

___

### fallbackSite

• `Optional` **fallbackSite**: `string`

404 page, default is value of `homeSite`.

#### Defined in

[DOM/Router.ts:27](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L27)

___

### frame

• **frame**: [`DomFrame`](../classes/DomFrame.md)

`photon.DomFrame` to inject the page.

#### Defined in

[DOM/Router.ts:19](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L19)

___

### homeAsEmpty

• `Optional` **homeAsEmpty**: `boolean`

Set this to `true` if you want the home page to be displayed as website root, `false` if not (default is `true`)

#### Defined in

[DOM/Router.ts:25](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L25)

___

### homeSite

• `Optional` **homeSite**: `string`

Home page (default is `"home"`).

#### Defined in

[DOM/Router.ts:23](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L23)

___

### siteNameClassPushElement

• `Optional` **siteNameClassPushElement**: `HTMLElement`

The `HTMLElement` to push the current page title as class (default is `document.body`).

#### Defined in

[DOM/Router.ts:29](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L29)

___

### sitemap

• **sitemap**: `Set`<`string`\>

Set of all available subpages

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

#### Defined in

[DOM/Router.ts:31](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L31)
