[@frank-mayer/photon](../README.md) / [Exports](../modules.md) / Router

# Class: Router

The router offers high-performance, asynchronous and cached loading of subpages.

Standard settings require your subpages to be stored as HTML files in a "content" folder, which is in the root directory of your web server.
```
📦 root
┗ 📂 content
  ┣ 📜 foo.html
  ┣ 📜 bar.html
  ┗ 📜 baz.html
```

You can change the file extension from html to something else like php using the `ext` setting.

In addition, only paths of the main domain are routed (this can be overwritten using `getCurrentSubPageName` and `pageTitleToHref`).

To do special things after the HTML-injection, you can subscribe to the `injected` event:
```typescript
router.addEventListener("injected", (ev) => {
  ...
});
```

To link an anchor tag to the [`Router`](https://github.com/Frank-Mayer/photon/wiki/Router), add a `route` attribute with the name of the subpage.
```html
<a route="about">Linked to /content/about.html</a>
<a route="home" href="/">Linked to /content/home.html</a>
```

If no `href` attribute is given, it will be added automatically using the `pageTitleToHref` method.

You can specify the trigger of a routing anchor tag using the `trigger` attribute:
```html
<a route="info" trigger="mouseenter">Info</a>
```

## Hierarchy

- **`Router`**

  ↳ [`MultiLanguageRouter`](MultiLanguageRouter.md)

## Table of contents

### Constructors

- [constructor](Router.md#constructor)

### Properties

- [eventMap](Router.md#eventmap)
- [ext](Router.md#ext)
- [fallbackSite](Router.md#fallbacksite)
- [frame](Router.md#frame)
- [homeAsEmpty](Router.md#homeasempty)
- [homeSite](Router.md#homesite)
- [lastLocation](Router.md#lastlocation)
- [setWindowTitle](Router.md#setwindowtitle)
- [siteNameClassPushElement](Router.md#sitenameclasspushelement)
- [sitemap](Router.md#sitemap)

### Methods

- [addEventListener](Router.md#addeventlistener)
- [getCurrentSubPageName](Router.md#getcurrentsubpagename)
- [getPage](Router.md#getpage)
- [linkAnchorsToRouter](Router.md#linkanchorstorouter)
- [onPopState](Router.md#onpopstate)
- [pageTitleToHref](Router.md#pagetitletohref)
- [pageTitleToStoreLocation](Router.md#pagetitletostorelocation)
- [preloadSubpages](Router.md#preloadsubpages)
- [pushState](Router.md#pushstate)
- [removeEventListener](Router.md#removeeventlistener)
- [replaceState](Router.md#replacestate)
- [setPage](Router.md#setpage)
- [triggerEvent](Router.md#triggerevent)
- [saveData](Router.md#savedata)

## Constructors

### constructor

• **new Router**(`options`, `additionalOptions?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`RouterOptions`](../interfaces/RouterOptions.md) | Router options |
| `additionalOptions` | [`AdditionalOptions`](../modules.md#additionaloptions) | - |

#### Defined in

[DOM/Router.ts:128](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L128)

## Properties

### eventMap

• `Protected` `Readonly` **eventMap**: `Map`<``"injected"``, [(`ev`: [`RouterEvent`](RouterEvent.md)<`string`\>) => `any`, AddEventListenerOptions?][]\>

#### Defined in

[DOM/Router.ts:115](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L115)

___

### ext

• `Protected` `Readonly` **ext**: `string`

#### Defined in

[DOM/Router.ts:113](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L113)

___

### fallbackSite

• `Protected` `Readonly` **fallbackSite**: `string`

The `HTMLElement` to push the current page title as class (default is `document.body`).

#### Defined in

[DOM/Router.ts:101](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L101)

___

### frame

• `Protected` `Readonly` **frame**: [`DomFrame`](DomFrame.md)

The sub-page Frame.

#### Defined in

[DOM/Router.ts:76](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L76)

___

### homeAsEmpty

• `Protected` `Readonly` **homeAsEmpty**: `boolean`

Set this to `true` if you want the home page to be displayed as website root, `false` if not (default is `true`)

#### Defined in

[DOM/Router.ts:91](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L91)

___

### homeSite

• `Protected` `Readonly` **homeSite**: `string`

Home page (default is `"home"`).

#### Defined in

[DOM/Router.ts:96](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L96)

___

### lastLocation

• `Protected` **lastLocation**: ``null`` \| `string`

Currently loaded path on the Frame.

#### Defined in

[DOM/Router.ts:81](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L81)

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

#### Defined in

[DOM/Router.ts:106](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L106)

___

### siteNameClassPushElement

• `Protected` `Readonly` **siteNameClassPushElement**: `HTMLElement`

the HTMLElement to push the current page title as class (default is document.body).

#### Defined in

[DOM/Router.ts:111](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L111)

___

### sitemap

• `Private` **sitemap**: `Set`<`string`\>

Set of all available subpages

#### Defined in

[DOM/Router.ts:86](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L86)

## Methods

### addEventListener

▸ **addEventListener**<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"injected"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`ev`: [`RouterEventMap`](../interfaces/RouterEventMap.md)[`K`]) => `any` |
| `options?` | `AddEventListenerOptions` |

#### Returns

`void`

#### Defined in

[DOM/Router.ts:377](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L377)

___

### getCurrentSubPageName

▸ `Protected` **getCurrentSubPageName**(): `string`

Gets the name of the page that should be displayed now

#### Returns

`string`

#### Defined in

[DOM/Router.ts:247](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L247)

___

### getPage

▸ **getPage**(): `string`

#### Returns

`string`

the current subPage name

#### Defined in

[DOM/Router.ts:271](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L271)

___

### linkAnchorsToRouter

▸ `Private` **linkAnchorsToRouter**(`root`): `NodeListOf`<`HTMLAnchorElement`\>

Links every anchor tags to the Router

#### Parameters

| Name | Type |
| :------ | :------ |
| `root` | `HTMLElement` |

#### Returns

`NodeListOf`<`HTMLAnchorElement`\>

#### Defined in

[DOM/Router.ts:207](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L207)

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

[DOM/Router.ts:345](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L345)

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

[DOM/Router.ts:264](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L264)

___

### pageTitleToStoreLocation

▸ `Protected` **pageTitleToStoreLocation**(`newPage`): `string`

Converts a given page page title into a path.

Default subpage location: /content/*.html

#### Parameters

| Name | Type |
| :------ | :------ |
| `newPage` | `string` |

#### Returns

`string`

#### Defined in

[DOM/Router.ts:257](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L257)

___

### preloadSubpages

▸ `Protected` **preloadSubpages**(): `void`

Preload all subpages in cache if Router.saveData returns `false`

#### Returns

`void`

#### Defined in

[DOM/Router.ts:182](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L182)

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

[DOM/Router.ts:354](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L354)

___

### removeEventListener

▸ **removeEventListener**<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"injected"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`ev`: [`RouterEventMap`](../interfaces/RouterEventMap.md)[`K`]) => `any` |
| `options?` | `AddEventListenerOptions` |

#### Returns

`void`

#### Defined in

[DOM/Router.ts:390](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L390)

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

[DOM/Router.ts:369](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L369)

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

#### Defined in

[DOM/Router.ts:280](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L280)

___

### triggerEvent

▸ `Private` **triggerEvent**<`K`\>(`type`, `cancelable`, `isTrusted`, `value`, `originalEvent?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"injected"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `cancelable` | `boolean` |
| `isTrusted` | `boolean` |
| `value` | `any` |
| `originalEvent?` | `Event` |

#### Returns

`void`

#### Defined in

[DOM/Router.ts:408](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L408)

___

### saveData

▸ `Static` `Protected` **saveData**(): `boolean`

Check wether or not to run the router in low data mode

#### Returns

`boolean`

#### Defined in

[DOM/Router.ts:163](https://github.com/Frank-Mayer/photon/blob/dfc9df9/DOM/Router.ts#L163)
