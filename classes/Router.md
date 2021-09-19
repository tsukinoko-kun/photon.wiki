[@frank-mayer/photon](../README.md) / [Exports](../modules.md) / Router

# Class: Router

The router offers high-performance, asynchronous and cached loading of subpages.

Standard settings require that your subpages are stored as HTML files in a "content" folder, which is in the root directory of your web server.
In addition, only paths of the main domain are routed (this can be overwritten using getCurrentSubPageName and pageTitleToHref).

To do special things after the HTML-injection, you can overwrite onInject (this method is by default empty).

To link an anchor tag to the router, add a "route" attribute with the title of the subpage.
```html
<a route="about">About</a>
<a route="home" href="/">Home</a>
```
If no href attribute is given, it will be added automatically.

You can specify the trigger of a routing anchor tag using the trigger attribute:
```html
<a route="info" trigger="mouseenter">Info</a>
```

## Table of contents

### Constructors

- [constructor](Router.md#constructor)

### Properties

- [fallbackSite](Router.md#fallbacksite)
- [frame](Router.md#frame)
- [homeAsEmpty](Router.md#homeasempty)
- [homeSite](Router.md#homesite)
- [lastLocation](Router.md#lastlocation)
- [setWindowTitle](Router.md#setwindowtitle)
- [siteNameClassPushElement](Router.md#sitenameclasspushelement)
- [sitemap](Router.md#sitemap)

### Methods

- [getCurrentSubPageName](Router.md#getcurrentsubpagename)
- [getPage](Router.md#getpage)
- [linkAnchorsToRouter](Router.md#linkanchorstorouter)
- [onInject](Router.md#oninject)
- [onPopState](Router.md#onpopstate)
- [pageTitleToHref](Router.md#pagetitletohref)
- [pageTitleToStoreLocation](Router.md#pagetitletostorelocation)
- [preloadSubpages](Router.md#preloadsubpages)
- [pushState](Router.md#pushstate)
- [replaceState](Router.md#replacestate)
- [saveData](Router.md#savedata)
- [setPage](Router.md#setpage)

## Constructors

### constructor

• **new Router**(`param`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | `Object` |
| `param.fallbackSite?` | `string` |
| `param.frame` | [`DomFrame`](DomFrame.md) |
| `param.homeAsEmpty?` | `boolean` |
| `param.homeSite?` | `string` |
| `param.siteNameClassPushElement?` | `HTMLElement` |
| `param.sitemap` | `Set`<`string`\> |
| `param.setWindowTitle?` | (`newPage`: `string`) => `string` |

#### Defined in

[DOM/Router.ts:54](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L54)

## Properties

### fallbackSite

• `Protected` `Readonly` **fallbackSite**: `string`

#### Defined in

[DOM/Router.ts:40](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L40)

___

### frame

• `Protected` `Readonly` **frame**: [`DomFrame`](DomFrame.md)

The sub-page Frame.

#### Defined in

[DOM/Router.ts:28](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L28)

___

### homeAsEmpty

• `Protected` `Readonly` **homeAsEmpty**: `boolean`

#### Defined in

[DOM/Router.ts:37](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L37)

___

### homeSite

• `Protected` `Readonly` **homeSite**: `string`

#### Defined in

[DOM/Router.ts:39](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L39)

___

### lastLocation

• `Protected` **lastLocation**: ``null`` \| `string`

Currently loaded path on the Frame.

#### Defined in

[DOM/Router.ts:33](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L33)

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

[DOM/Router.ts:41](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L41)

___

### siteNameClassPushElement

• `Protected` `Readonly` **siteNameClassPushElement**: `HTMLElement`

#### Defined in

[DOM/Router.ts:43](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L43)

___

### sitemap

• `Private` **sitemap**: `Set`<`string`\>

#### Defined in

[DOM/Router.ts:35](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L35)

## Methods

### getCurrentSubPageName

▸ `Protected` **getCurrentSubPageName**(): `string`

Gets the name of the page that should be displayed now

#### Returns

`string`

#### Defined in

[DOM/Router.ts:166](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L166)

___

### getPage

▸ **getPage**(): `string`

#### Returns

`string`

the current subPage name

#### Defined in

[DOM/Router.ts:196](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L196)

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

[DOM/Router.ts:127](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L127)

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

[DOM/Router.ts:189](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L189)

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

[DOM/Router.ts:261](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L261)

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

[DOM/Router.ts:182](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L182)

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

[DOM/Router.ts:175](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L175)

___

### preloadSubpages

▸ `Protected` **preloadSubpages**(): `void`

Preload all subpages in cache

#### Returns

`void`

#### Defined in

[DOM/Router.ts:102](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L102)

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

[DOM/Router.ts:270](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L270)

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

#### Defined in

[DOM/Router.ts:285](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L285)

___

### saveData

▸ `Protected` **saveData**(): `boolean`

#### Returns

`boolean`

#### Defined in

[DOM/Router.ts:83](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L83)

___

### setPage

▸ **setPage**(`newPage`, `setState?`): `Promise`<`void`\>

Injects the content of a given sub-page into the sub-page Frame.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `newPage` | `string` | `undefined` | has to be listed in the sitemap. |
| `setState` | `boolean` | `true` | should the url be set? Default is true. |

#### Returns

`Promise`<`void`\>

#### Defined in

[DOM/Router.ts:205](https://github.com/Frank-Mayer/photon/blob/84ef301/src/DOM/Router.ts#L205)
