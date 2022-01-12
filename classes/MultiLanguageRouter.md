[@frank-mayer/photon](./README) / [Exports](./modules) / MultiLanguageRouter

# Class: MultiLanguageRouter

The `MultiLanguageRouter` is an extension of [`Router`](https://github.com/Frank-Mayer/photon/wiki/Router) that supports multilingual pages.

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

- [`Router`](Router)

  ↳ **`MultiLanguageRouter`**

## Table of contents

### Constructors

- [constructor](MultiLanguageRouter#constructor)

### Properties

- [defaultLanguage](MultiLanguageRouter#defaultlanguage)
- [eventMap](MultiLanguageRouter#eventmap)
- [ext](MultiLanguageRouter#ext)
- [fallbackSite](MultiLanguageRouter#fallbacksite)
- [frame](MultiLanguageRouter#frame)
- [homeAsEmpty](MultiLanguageRouter#homeasempty)
- [homeSite](MultiLanguageRouter#homesite)
- [lang](MultiLanguageRouter#lang)
- [languages](MultiLanguageRouter#languages)
- [lastLocation](MultiLanguageRouter#lastlocation)
- [setWindowTitle](MultiLanguageRouter#setwindowtitle)
- [siteNameClassPushElement](MultiLanguageRouter#sitenameclasspushelement)
- [sitemap](MultiLanguageRouter#sitemap)

### Accessors

- [element](MultiLanguageRouter#element)
- [path](MultiLanguageRouter#path)

### Methods

- [addEventListener](MultiLanguageRouter#addeventlistener)
- [getCurrentSubPageName](MultiLanguageRouter#getcurrentsubpagename)
- [getLang](MultiLanguageRouter#getlang)
- [getPage](MultiLanguageRouter#getpage)
- [linkAnchorsToRouter](MultiLanguageRouter#linkanchorstorouter)
- [onPopState](MultiLanguageRouter#onpopstate)
- [pageTitleToHref](MultiLanguageRouter#pagetitletohref)
- [pageTitleToStoreLocation](MultiLanguageRouter#pagetitletostorelocation)
- [preloadSubpages](MultiLanguageRouter#preloadsubpages)
- [pushState](MultiLanguageRouter#pushstate)
- [removeEventListener](MultiLanguageRouter#removeeventlistener)
- [replaceState](MultiLanguageRouter#replacestate)
- [setLang](MultiLanguageRouter#setlang)
- [setPage](MultiLanguageRouter#setpage)
- [updateDocLang](MultiLanguageRouter#updatedoclang)
- [saveData](MultiLanguageRouter#savedata)

## Constructors

### constructor

• **new MultiLanguageRouter**(`options`, `additionalOptions?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`MultiLanguageRouterOptions`](./MultiLanguageRouterOptions) |
| `additionalOptions` | [`AdditionalOptions`](./modules#additionaloptions) |

#### Overrides

[Router](Router).[constructor](Router#constructor)

#### Defined in

[DOM/MultiLanguageRouter.ts:236](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L236)

## Properties

### defaultLanguage

• `Protected` **defaultLanguage**: `string`

Fallback language if auto detection failed

#### Defined in

[DOM/MultiLanguageRouter.ts:234](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L234)

___

### eventMap

• `Protected` `Readonly` **eventMap**: `Map`<keyof [`RouterEventMap`](./RouterEventMap), [`RouterEventListenerCallback`<keyof [`RouterEventMap`](./RouterEventMap)\>, AddEventListenerOptions?][]\>

Location to store event listeners

#### Inherited from

[Router](Router).[eventMap](Router#eventmap)

#### Defined in

[DOM/Router.ts:121](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L121)

___

### ext

• `Protected` `Readonly` **ext**: `string`

File extension, default is html

#### Inherited from

[Router](Router).[ext](Router#ext)

#### Defined in

[DOM/Router.ts:118](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L118)

___

### fallbackSite

• `Protected` `Readonly` **fallbackSite**: `string`

The `HTMLElement` to push the current page title as class (default is `document.body`).

#### Inherited from

[Router](Router).[fallbackSite](Router#fallbacksite)

#### Defined in

[DOM/Router.ts:105](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L105)

___

### frame

• `Protected` `Readonly` **frame**: [`DomFrame`](DomFrame)

The sub-page Frame.

#### Inherited from

[Router](Router).[frame](Router#frame)

#### Defined in

[DOM/Router.ts:80](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L80)

___

### homeAsEmpty

• `Protected` `Readonly` **homeAsEmpty**: `boolean`

Set this to `true` if you want the home page to be displayed as website root, `false` if not (default is `true`)

#### Inherited from

[Router](Router).[homeAsEmpty](Router#homeasempty)

#### Defined in

[DOM/Router.ts:95](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L95)

___

### homeSite

• `Protected` `Readonly` **homeSite**: `string`

Home page (default is `"home"`).

#### Inherited from

[Router](Router).[homeSite](Router#homesite)

#### Defined in

[DOM/Router.ts:100](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L100)

___

### lang

• `Protected` `Optional` **lang**: `string`

Current applied language

#### Defined in

[DOM/MultiLanguageRouter.ts:230](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L230)

___

### languages

• `Protected` **languages**: `Set`<`string`\>

`Array` of the supported languages, first is default

#### Defined in

[DOM/MultiLanguageRouter.ts:232](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L232)

___

### lastLocation

• `Protected` **lastLocation**: ``null`` \| `string`

Currently loaded path on the Frame.

#### Inherited from

[Router](Router).[lastLocation](Router#lastlocation)

#### Defined in

[DOM/Router.ts:85](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L85)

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

[Router](Router).[setWindowTitle](Router#setwindowtitle)

#### Defined in

[DOM/Router.ts:110](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L110)

___

### siteNameClassPushElement

• `Protected` `Readonly` **siteNameClassPushElement**: `HTMLElement`

the HTMLElement to push the current page title as class (default is document.body).

#### Inherited from

[Router](Router).[siteNameClassPushElement](Router#sitenameclasspushelement)

#### Defined in

[DOM/Router.ts:115](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L115)

___

### sitemap

• `Protected` **sitemap**: `Set`<`string`\>

Set of all available subpages

#### Inherited from

[Router](Router).[sitemap](Router#sitemap)

#### Defined in

[DOM/Router.ts:90](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L90)

## Accessors

### element

• `get` **element**(): `HTMLElement`

#### Returns

`HTMLElement`

#### Defined in

[DOM/Router.ts:73](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L73)

___

### path

• `get` **path**(): `string`[]

Get the current location path as string Array.

#### Returns

`string`[]

#### Defined in

[DOM/Router.ts:168](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L168)

## Methods

### addEventListener

▸ **addEventListener**<`K`\>(`type`, `listener`, `options?`): `void`

The addEventListener() method sets up a function that will be called whenever the specified event is delivered to the target.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RouterEventMap`](./RouterEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | `RouterEventListenerCallback`<`K`\> & `RouterEventListenerCallback`<keyof [`RouterEventMap`](./RouterEventMap)\> |
| `options?` | `AddEventListenerOptions` |

#### Returns

`void`

#### Inherited from

[Router](Router).[addEventListener](Router#addeventlistener)

#### Defined in

[DOM/Router.ts:398](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L398)

___

### getCurrentSubPageName

▸ `Protected` **getCurrentSubPageName**(): `string`

Gets the name of the page that should be displayed now

#### Returns

`string`

#### Overrides

[Router](Router).[getCurrentSubPageName](Router#getcurrentsubpagename)

#### Defined in

[DOM/MultiLanguageRouter.ts:306](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L306)

___

### getLang

▸ **getLang**(): `string`

Find language to use

#### Returns

`string`

#### Defined in

[DOM/MultiLanguageRouter.ts:275](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L275)

___

### getPage

▸ **getPage**(): `string`

#### Returns

`string`

the current subPage name

#### Inherited from

[Router](Router).[getPage](Router#getpage)

#### Defined in

[DOM/Router.ts:268](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L268)

___

### linkAnchorsToRouter

▸ **linkAnchorsToRouter**(`root`): `NodeListOf`<`HTMLAnchorElement`\>

Links every anchor tags to the Router.

#### Parameters

| Name | Type |
| :------ | :------ |
| `root` | `HTMLElement` \| `ShadowRoot` |

#### Returns

`NodeListOf`<`HTMLAnchorElement`\>

#### Inherited from

[Router](Router).[linkAnchorsToRouter](Router#linkanchorstorouter)

#### Defined in

[DOM/Router.ts:204](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L204)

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

[Router](Router).[onPopState](Router#onpopstate)

#### Defined in

[DOM/Router.ts:363](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L363)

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

[Router](Router).[pageTitleToHref](Router#pagetitletohref)

#### Defined in

[DOM/MultiLanguageRouter.ts:320](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L320)

___

### pageTitleToStoreLocation

▸ `Protected` **pageTitleToStoreLocation**(`newPage`, `language?`): `string`

Converts a given page page title into a path.

Default subpage location: /content/{language}/*.html

#### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |
| `language?` | `string` |

#### Returns

`string`

#### Overrides

[Router](Router).[pageTitleToStoreLocation](Router#pagetitletostorelocation)

#### Defined in

[DOM/MultiLanguageRouter.ts:329](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L329)

___

### preloadSubpages

▸ `Protected` **preloadSubpages**(): `void`

Preload all subpages in cache if Router.saveData returns `false`

#### Returns

`void`

#### Overrides

[Router](Router).[preloadSubpages](Router#preloadsubpages)

#### Defined in

[DOM/MultiLanguageRouter.ts:251](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L251)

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

[Router](Router).[pushState](Router#pushstate)

#### Defined in

[DOM/Router.ts:372](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L372)

___

### removeEventListener

▸ **removeEventListener**<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RouterEventMap`](./RouterEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | `RouterEventListenerCallback`<`K`\> |
| `options?` | `AddEventListenerOptions` |

#### Returns

`void`

#### Inherited from

[Router](Router).[removeEventListener](Router#removeeventlistener)

#### Defined in

[DOM/Router.ts:419](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L419)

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

[Router](Router).[replaceState](Router#replacestate)

#### Defined in

[DOM/Router.ts:387](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L387)

___

### setLang

▸ **setLang**(`lang`, `originalEvent?`): `void`

Change language to display

#### Parameters

| Name | Type |
| :------ | :------ |
| `lang` | `string` |
| `originalEvent?` | `Event` |

#### Returns

`void`

#### Defined in

[DOM/MultiLanguageRouter.ts:264](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L264)

___

### setPage

▸ **setPage**(`newPage`, `setState?`, `originalEvent?`): `Promise`<`void`\>

Injects the content of a given sub-page into the sub-page Frame.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `newPage` | `string` | `undefined` | has to be listed in the `sitemap`. |
| `setState` | `boolean` | `true` | should the url be set? Default is `true`. |
| `originalEvent?` | `Event` | `undefined` | - |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Router](Router).[setPage](Router#setpage)

#### Defined in

[DOM/Router.ts:277](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L277)

___

### updateDocLang

▸ `Protected` **updateDocLang**(`lang`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `lang` | `string` |

#### Returns

`string`

#### Defined in

[DOM/MultiLanguageRouter.ts:314](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/MultiLanguageRouter.ts#L314)

___

### saveData

▸ `Static` `Protected` **saveData**(): `boolean`

Check wether or not to run the router in low data mode

#### Returns

`boolean`

#### Inherited from

[Router](Router).[saveData](Router#savedata)

#### Defined in

[DOM/Router.ts:175](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L175)
