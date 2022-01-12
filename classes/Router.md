[@frank-mayer/photon](./README) / [Exports](./modules) / Router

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

  ↳ [`MultiLanguageRouter`](MultiLanguageRouter)

## Table of contents

### Constructors

- [constructor](Router#constructor)

### Properties

- [eventMap](Router#eventmap)
- [ext](Router#ext)
- [fallbackSite](Router#fallbacksite)
- [frame](Router#frame)
- [homeAsEmpty](Router#homeasempty)
- [homeSite](Router#homesite)
- [lastLocation](Router#lastlocation)
- [setWindowTitle](Router#setwindowtitle)
- [siteNameClassPushElement](Router#sitenameclasspushelement)
- [sitemap](Router#sitemap)

### Accessors

- [element](Router#element)
- [path](Router#path)

### Methods

- [addEventListener](Router#addeventlistener)
- [getCurrentSubPageName](Router#getcurrentsubpagename)
- [getPage](Router#getpage)
- [linkAnchorsToRouter](Router#linkanchorstorouter)
- [onPopState](Router#onpopstate)
- [pageTitleToHref](Router#pagetitletohref)
- [pageTitleToStoreLocation](Router#pagetitletostorelocation)
- [preloadSubpages](Router#preloadsubpages)
- [pushState](Router#pushstate)
- [removeEventListener](Router#removeeventlistener)
- [replaceState](Router#replacestate)
- [setPage](Router#setpage)
- [triggerEvent](Router#triggerevent)
- [saveData](Router#savedata)

## Constructors

### constructor

• **new Router**(`options`, `additionalOptions?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`RouterOptions`](./RouterOptions) | Router options |
| `additionalOptions` | [`AdditionalOptions`](./modules#additionaloptions) | - |

#### Defined in

[DOM/Router.ts:129](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L129)

## Properties

### eventMap

• `Protected` `Readonly` **eventMap**: `Map`<keyof [`RouterEventMap`](./RouterEventMap), [`RouterEventListenerCallback`<keyof [`RouterEventMap`](./RouterEventMap)\>, AddEventListenerOptions?][]\>

Location to store event listeners

#### Defined in

[DOM/Router.ts:121](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L121)

___

### ext

• `Protected` `Readonly` **ext**: `string`

File extension, default is html

#### Defined in

[DOM/Router.ts:118](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L118)

___

### fallbackSite

• `Protected` `Readonly` **fallbackSite**: `string`

The `HTMLElement` to push the current page title as class (default is `document.body`).

#### Defined in

[DOM/Router.ts:105](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L105)

___

### frame

• `Protected` `Readonly` **frame**: [`DomFrame`](DomFrame)

The sub-page Frame.

#### Defined in

[DOM/Router.ts:80](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L80)

___

### homeAsEmpty

• `Protected` `Readonly` **homeAsEmpty**: `boolean`

Set this to `true` if you want the home page to be displayed as website root, `false` if not (default is `true`)

#### Defined in

[DOM/Router.ts:95](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L95)

___

### homeSite

• `Protected` `Readonly` **homeSite**: `string`

Home page (default is `"home"`).

#### Defined in

[DOM/Router.ts:100](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L100)

___

### lastLocation

• `Protected` **lastLocation**: ``null`` \| `string`

Currently loaded path on the Frame.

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

#### Defined in

[DOM/Router.ts:110](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L110)

___

### siteNameClassPushElement

• `Protected` `Readonly` **siteNameClassPushElement**: `HTMLElement`

the HTMLElement to push the current page title as class (default is document.body).

#### Defined in

[DOM/Router.ts:115](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L115)

___

### sitemap

• `Protected` **sitemap**: `Set`<`string`\>

Set of all available subpages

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

#### Defined in

[DOM/Router.ts:398](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L398)

___

### getCurrentSubPageName

▸ `Protected` **getCurrentSubPageName**(): `string`

Gets the name of the page that should be displayed now

#### Returns

`string`

#### Defined in

[DOM/Router.ts:244](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L244)

___

### getPage

▸ **getPage**(): `string`

#### Returns

`string`

the current subPage name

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

#### Defined in

[DOM/Router.ts:261](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L261)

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

[DOM/Router.ts:254](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L254)

___

### preloadSubpages

▸ `Protected` **preloadSubpages**(): `void`

Preload all subpages in cache if Router.saveData returns `false`

#### Returns

`void`

#### Defined in

[DOM/Router.ts:191](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L191)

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

#### Defined in

[DOM/Router.ts:387](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L387)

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

#### Defined in

[DOM/Router.ts:277](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L277)

___

### triggerEvent

▸ `Private` **triggerEvent**<`K`\>(`type`, `isTrusted`, `value`, `originalEvent?`, `cancel?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RouterEventMap`](./RouterEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `isTrusted` | `boolean` |
| `value` | [`RouterEventMap`](./RouterEventMap)[`K`][``"value"``] |
| `originalEvent?` | `Event` |
| `cancel?` | `Function` |

#### Returns

`void`

#### Defined in

[DOM/Router.ts:437](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L437)

___

### saveData

▸ `Static` `Protected` **saveData**(): `boolean`

Check wether or not to run the router in low data mode

#### Returns

`boolean`

#### Defined in

[DOM/Router.ts:175](https://github.com/Frank-Mayer/photon/blob/4e33013/DOM/Router.ts#L175)
