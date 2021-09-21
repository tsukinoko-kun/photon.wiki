[@frank-mayer/photon](../README.md) / [Exports](../modules.md) / MultiLanguageRouter

# Class: MultiLanguageRouter

The `MultiLanguageRouter` is an extension of `Router` that supports multilingual pages.

With the default settings, there must be folders for each language in the content folder, which is located in the root directory. Place all subpages as HTML files in each language folder.

```
📦 root
┗ 📂 content
  ┣ 📂 en
  ┃ ┣ 📜 foo.html
  ┃ ┣ 📜 bar.html
  ┃ ┗ 📜 baz.html
  ┣ 📂 de
  ┃ ┣ 📜 foo.html
  ┃ ┣ 📜 bar.html
  ┃ ┗ 📜 baz.html
  ┗ 📂 ja
    ┣ 📜 foo.html
    ┣ 📜 bar.html
    ┗ 📜 baz.html
```

Apart from that, `MultiLanguageRouter` behaves exactly like [`Router`](https://github.com/Frank-Mayer/photon/blob/main/src/DOM/Router.ts). Look there for more information.

## Hierarchy

- [`Router`](Router.md)

  ↳ **`MultiLanguageRouter`**

## Table of contents

### Constructors

- [constructor](MultiLanguageRouter.md#constructor)

### Properties

- [defaultLanguage](MultiLanguageRouter.md#defaultlanguage)
- [fallbackSite](MultiLanguageRouter.md#fallbacksite)
- [frame](MultiLanguageRouter.md#frame)
- [homeAsEmpty](MultiLanguageRouter.md#homeasempty)
- [homeSite](MultiLanguageRouter.md#homesite)
- [lang](MultiLanguageRouter.md#lang)
- [languages](MultiLanguageRouter.md#languages)
- [lastLocation](MultiLanguageRouter.md#lastlocation)
- [setWindowTitle](MultiLanguageRouter.md#setwindowtitle)
- [siteNameClassPushElement](MultiLanguageRouter.md#sitenameclasspushelement)

### Methods

- [getCurrentSubPageName](MultiLanguageRouter.md#getcurrentsubpagename)
- [getLang](MultiLanguageRouter.md#getlang)
- [getPage](MultiLanguageRouter.md#getpage)
- [onInject](MultiLanguageRouter.md#oninject)
- [onPopState](MultiLanguageRouter.md#onpopstate)
- [pageTitleToHref](MultiLanguageRouter.md#pagetitletohref)
- [pageTitleToStoreLocation](MultiLanguageRouter.md#pagetitletostorelocation)
- [preloadSubpages](MultiLanguageRouter.md#preloadsubpages)
- [pushState](MultiLanguageRouter.md#pushstate)
- [replaceState](MultiLanguageRouter.md#replacestate)
- [setPage](MultiLanguageRouter.md#setpage)
- [updateDocLang](MultiLanguageRouter.md#updatedoclang)
- [saveData](MultiLanguageRouter.md#savedata)

## Constructors

### constructor

• **new MultiLanguageRouter**(`options`, `additionalOptions?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`MultiLanguageRouterOptions`](../interfaces/MultiLanguageRouterOptions.md) |
| `additionalOptions` | [`AdditionalOptions`](../modules.md#additionaloptions) |

#### Overrides

[Router](Router.md).[constructor](Router.md#constructor)

#### Defined in

[DOM/MultiLanguageRouter.ts:235](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L235)

## Properties

### defaultLanguage

• `Protected` **defaultLanguage**: [`language`](../modules.md#language)

Fallback language if auto detection failed

#### Defined in

[DOM/MultiLanguageRouter.ts:233](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L233)

___

### fallbackSite

• `Protected` `Readonly` **fallbackSite**: `string`

The `HTMLElement` to push the current page title as class (default is `document.body`).

#### Inherited from

[Router](Router.md).[fallbackSite](Router.md#fallbacksite)

#### Defined in

[DOM/Router.ts:91](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L91)

___

### frame

• `Protected` `Readonly` **frame**: [`DomFrame`](DomFrame.md)

The sub-page Frame.

#### Inherited from

[Router](Router.md).[frame](Router.md#frame)

#### Defined in

[DOM/Router.ts:66](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L66)

___

### homeAsEmpty

• `Protected` `Readonly` **homeAsEmpty**: `boolean`

Set this to `true` if you want the home page to be displayed as website root, `false` if not (default is `true`)

#### Inherited from

[Router](Router.md).[homeAsEmpty](Router.md#homeasempty)

#### Defined in

[DOM/Router.ts:81](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L81)

___

### homeSite

• `Protected` `Readonly` **homeSite**: `string`

Home page (default is `"home"`).

#### Inherited from

[Router](Router.md).[homeSite](Router.md#homesite)

#### Defined in

[DOM/Router.ts:86](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L86)

___

### lang

• `Protected` `Optional` **lang**: [`language`](../modules.md#language)

Current applied language

#### Defined in

[DOM/MultiLanguageRouter.ts:229](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L229)

___

### languages

• `Protected` **languages**: `Set`<[`language`](../modules.md#language)\>

`Array` of the supported languages, first is default

#### Defined in

[DOM/MultiLanguageRouter.ts:231](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L231)

___

### lastLocation

• `Protected` **lastLocation**: ``null`` \| `string`

Currently loaded path on the Frame.

#### Inherited from

[Router](Router.md).[lastLocation](Router.md#lastlocation)

#### Defined in

[DOM/Router.ts:71](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L71)

___

### setWindowTitle

• `Protected` `Optional` `Readonly` **setWindowTitle**: (`newPage`: `string`) => `string`

#### Type declaration

▸ (`newPage`): `string`

If the title of the tab should be updated with the subpage, put a function in here that returns the title.

##### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

##### Returns

`string`

#### Inherited from

[Router](Router.md).[setWindowTitle](Router.md#setwindowtitle)

#### Defined in

[DOM/Router.ts:96](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L96)

___

### siteNameClassPushElement

• `Protected` `Readonly` **siteNameClassPushElement**: `HTMLElement`

the HTMLElement to push the current page title as class (default is document.body).

#### Inherited from

[Router](Router.md).[siteNameClassPushElement](Router.md#sitenameclasspushelement)

#### Defined in

[DOM/Router.ts:101](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L101)

## Methods

### getCurrentSubPageName

▸ `Protected` **getCurrentSubPageName**(): `string`

Gets the name of the page that should be displayed now

#### Returns

`string`

#### Overrides

[Router](Router.md).[getCurrentSubPageName](Router.md#getcurrentsubpagename)

#### Defined in

[DOM/MultiLanguageRouter.ts:286](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L286)

___

### getLang

▸ **getLang**(): [`language`](../modules.md#language)

Find language to use

#### Returns

[`language`](../modules.md#language)

#### Defined in

[DOM/MultiLanguageRouter.ts:253](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L253)

___

### getPage

▸ **getPage**(): `string`

#### Returns

`string`

the current subPage name

#### Inherited from

[Router](Router.md).[getPage](Router.md#getpage)

#### Defined in

[DOM/Router.ts:254](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L254)

___

### onInject

▸ `Protected` **onInject**(`_newPage`): `void`

Load special sub-page content if needed.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_newPage` | `string` |

#### Returns

`void`

#### Inherited from

[Router](Router.md).[onInject](Router.md#oninject)

#### Defined in

[DOM/Router.ts:247](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L247)

___

### onPopState

▸ `Protected` **onPopState**(`ev`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `ev` | `PopStateEvent` |

#### Returns

`void`

#### Inherited from

[Router](Router.md).[onPopState](Router.md#onpopstate)

#### Defined in

[DOM/Router.ts:319](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L319)

___

### pageTitleToHref

▸ `Protected` **pageTitleToHref**(`newPage`): `string`

 Converts a given page title to the associated href attribute value

#### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

#### Returns

`string`

#### Overrides

[Router](Router.md).[pageTitleToHref](Router.md#pagetitletohref)

#### Defined in

[DOM/MultiLanguageRouter.ts:300](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L300)

___

### pageTitleToStoreLocation

▸ `Protected` **pageTitleToStoreLocation**(`newPage`): `string`

Converts a given page page title into a path.

Default subpage location: /content/{language}/*.html

#### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

#### Returns

`string`

#### Overrides

[Router](Router.md).[pageTitleToStoreLocation](Router.md#pagetitletostorelocation)

#### Defined in

[DOM/MultiLanguageRouter.ts:309](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L309)

___

### preloadSubpages

▸ `Protected` **preloadSubpages**(): `void`

Preload all subpages in cache if Router.saveData returns `false`

#### Returns

`void`

#### Inherited from

[Router](Router.md).[preloadSubpages](Router.md#preloadsubpages)

#### Defined in

[DOM/Router.ts:158](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L158)

___

### pushState

▸ `Protected` **pushState**(`newPage`): `void`

Push a new location to the url without reloading the page.

#### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

#### Returns

`void`

#### Inherited from

[Router](Router.md).[pushState](Router.md#pushstate)

#### Defined in

[DOM/Router.ts:328](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L328)

___

### replaceState

▸ `Protected` **replaceState**(`newPage`): `void`

Replace the location url without reloading the page.

#### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

#### Returns

`void`

#### Inherited from

[Router](Router.md).[replaceState](Router.md#replacestate)

#### Defined in

[DOM/Router.ts:343](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L343)

___

### setPage

▸ **setPage**(`newPage`, `setState?`): `Promise`<`void`\>

Injects the content of a given sub-page into the sub-page Frame.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `newPage` | `string` | `undefined` | has to be listed in the `sitemap`. |
| `setState` | `boolean` | `true` | should the url be set? Default is `true`. |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Router](Router.md).[setPage](Router.md#setpage)

#### Defined in

[DOM/Router.ts:263](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L263)

___

### updateDocLang

▸ `Protected` **updateDocLang**(`lang`): [`language`](../modules.md#language)

#### Parameters

| Name | Type |
| :------ | :------ |
| `lang` | [`language`](../modules.md#language) |

#### Returns

[`language`](../modules.md#language)

#### Defined in

[DOM/MultiLanguageRouter.ts:294](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/MultiLanguageRouter.ts#L294)

___

### saveData

▸ `Static` `Protected` **saveData**(): `boolean`

Check wether or not to run the router in low data mode

#### Returns

`boolean`

#### Inherited from

[Router](Router.md).[saveData](Router.md#savedata)

#### Defined in

[DOM/Router.ts:139](https://github.com/Frank-Mayer/photon/blob/fca38cd/src/DOM/Router.ts#L139)
