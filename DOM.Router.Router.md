# Class: Router

[DOM/Router](../wiki/DOM.Router).Router

The router offers high-performance, asynchronous and cached loading of subpages.

Standard settings require that your subpages are stored as HTML files in a "content" folder, which is in the root directory of your web server.
In addition, only paths of the main domain are routed (this can be overwritten using getCurrentSubPageName and pageTitleToHref).

To do special things after the HTML-injection, you can overwrite onInject (this method is by default empty).

To link an anchor tag to the router, add a "route" attribute with the title of the subpage.
```html
<a route="about">About</a>
<a route="home">Home</a>
```
If no href attribute is given, it will be added automatically.

## Table of contents

### Constructors

- [constructor](../wiki/DOM.Router.Router#constructor)

### Properties

- [fallbackSite](../wiki/DOM.Router.Router#fallbacksite)
- [frame](../wiki/DOM.Router.Router#frame)
- [homeAsEmpty](../wiki/DOM.Router.Router#homeasempty)
- [homeSite](../wiki/DOM.Router.Router#homesite)
- [lastLocation](../wiki/DOM.Router.Router#lastlocation)
- [setWindowTitle](../wiki/DOM.Router.Router#setwindowtitle)
- [siteNameClassPushElement](../wiki/DOM.Router.Router#sitenameclasspushelement)
- [sitemap](../wiki/DOM.Router.Router#sitemap)

### Methods

- [getCurrentSubPageName](../wiki/DOM.Router.Router#getcurrentsubpagename)
- [getPage](../wiki/DOM.Router.Router#getpage)
- [linkAnchorsToRouter](../wiki/DOM.Router.Router#linkanchorstorouter)
- [onInject](../wiki/DOM.Router.Router#oninject)
- [onPopState](../wiki/DOM.Router.Router#onpopstate)
- [pageTitleToHref](../wiki/DOM.Router.Router#pagetitletohref)
- [pageTitleToStoreLocation](../wiki/DOM.Router.Router#pagetitletostorelocation)
- [preloadSubpages](../wiki/DOM.Router.Router#preloadsubpages)
- [pushState](../wiki/DOM.Router.Router#pushstate)
- [saveData](../wiki/DOM.Router.Router#savedata)
- [setPage](../wiki/DOM.Router.Router#setpage)

## Constructors

### constructor

• **new Router**(`param`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | `Object` |
| `param.fallbackSite?` | `string` |
| `param.frame` | [`DomFrame`](../wiki/DOM.DomFrame.DomFrame) |
| `param.homeAsEmpty?` | `boolean` |
| `param.homeSite?` | `string` |
| `param.siteNameClassPushElement?` | `HTMLElement` |
| `param.sitemap` | `Set`<`string`\> |
| `param.setWindowTitle?` |  |

#### Defined in

[src/DOM/Router.ts:48](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L48)

## Properties

### fallbackSite

• `Protected` `Readonly` **fallbackSite**: `string`

#### Defined in

[src/DOM/Router.ts:34](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L34)

___

### frame

• `Protected` `Readonly` **frame**: [`DomFrame`](../wiki/DOM.DomFrame.DomFrame)

The sub-page Frame.

#### Defined in

[src/DOM/Router.ts:22](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L22)

___

### homeAsEmpty

• `Protected` `Readonly` **homeAsEmpty**: `boolean`

#### Defined in

[src/DOM/Router.ts:31](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L31)

___

### homeSite

• `Protected` `Readonly` **homeSite**: `string`

#### Defined in

[src/DOM/Router.ts:33](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L33)

___

### lastLocation

• `Protected` **lastLocation**: `string`

Currently loaded path on the Frame.

#### Defined in

[src/DOM/Router.ts:27](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L27)

___

### setWindowTitle

• `Protected` `Optional` `Readonly` **setWindowTitle**: (`newPage`: `string`) => `string`

#### Type declaration

▸ (`newPage`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

##### Returns

`string`

#### Defined in

[src/DOM/Router.ts:35](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L35)

___

### siteNameClassPushElement

• `Protected` `Readonly` **siteNameClassPushElement**: `HTMLElement`

#### Defined in

[src/DOM/Router.ts:37](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L37)

___

### sitemap

• `Private` **sitemap**: `Set`<`string`\>

#### Defined in

[src/DOM/Router.ts:29](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L29)

## Methods

### getCurrentSubPageName

▸ `Protected` **getCurrentSubPageName**(): `string`

Gets the name of the page that should be displayed now

#### Returns

`string`

#### Defined in

[src/DOM/Router.ts:156](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L156)

___

### getPage

▸ **getPage**(): `string`

#### Returns

`string`

the current subPage name

#### Defined in

[src/DOM/Router.ts:186](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L186)

___

### linkAnchorsToRouter

▸ `Private` **linkAnchorsToRouter**(`root`): `NodeListOf`<`HTMLAnchorElement`\>

Links every anchor tags to the router

#### Parameters

| Name | Type |
| :------ | :------ |
| `root` | `HTMLElement` |

#### Returns

`NodeListOf`<`HTMLAnchorElement`\>

#### Defined in

[src/DOM/Router.ts:118](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L118)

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

#### Defined in

[src/DOM/Router.ts:179](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L179)

___

### onPopState

▸ `Protected` **onPopState**(`ev`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `ev` | `PopStateEvent` |

#### Returns

`void`

#### Defined in

[src/DOM/Router.ts:250](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L250)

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

#### Defined in

[src/DOM/Router.ts:172](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L172)

___

### pageTitleToStoreLocation

▸ `Protected` **pageTitleToStoreLocation**(`newPage`): `string`

Converts a given page page title into a path
Default subpage location: /content/*.html

#### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

#### Returns

`string`

#### Defined in

[src/DOM/Router.ts:165](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L165)

___

### preloadSubpages

▸ `Protected` **preloadSubpages**(): `void`

Preload all subpages in cache

#### Returns

`void`

#### Defined in

[src/DOM/Router.ts:93](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L93)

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

#### Defined in

[src/DOM/Router.ts:259](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L259)

___

### saveData

▸ `Protected` **saveData**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/DOM/Router.ts:79](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L79)

___

### setPage

▸ **setPage**(`newPage`, `doPushState?`): `Promise`<`void`\>

Injects the content of a given sub-page into the sub-page Frame.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `newPage` | `string` | `undefined` | has to be listed in the sitemap. |
| `doPushState` | `boolean` | `true` | - |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/DOM/Router.ts:194](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/DOM/Router.ts#L194)
