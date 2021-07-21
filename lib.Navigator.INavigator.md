# Class: INavigator

[lib/Navigator](../wiki/lib.Navigator).INavigator

! experimental

## Hierarchy

- `Navigator`

  ↳ **`INavigator`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.Navigator.INavigator#constructor)

### Properties

- [activeVRDisplays](../wiki/lib.Navigator.INavigator#activevrdisplays)
- [appCodeName](../wiki/lib.Navigator.INavigator#appcodename)
- [appName](../wiki/lib.Navigator.INavigator#appname)
- [appVersion](../wiki/lib.Navigator.INavigator#appversion)
- [clipboard](../wiki/lib.Navigator.INavigator#clipboard)
- [connection](../wiki/lib.Navigator.INavigator#connection)
- [cookieEnabled](../wiki/lib.Navigator.INavigator#cookieenabled)
- [credentials](../wiki/lib.Navigator.INavigator#credentials)
- [doNotTrack](../wiki/lib.Navigator.INavigator#donottrack)
- [geolocation](../wiki/lib.Navigator.INavigator#geolocation)
- [hardwareConcurrency](../wiki/lib.Navigator.INavigator#hardwareconcurrency)
- [language](../wiki/lib.Navigator.INavigator#language)
- [languages](../wiki/lib.Navigator.INavigator#languages)
- [maxTouchPoints](../wiki/lib.Navigator.INavigator#maxtouchpoints)
- [mediaDevices](../wiki/lib.Navigator.INavigator#mediadevices)
- [mimeTypes](../wiki/lib.Navigator.INavigator#mimetypes)
- [msManipulationViewsEnabled](../wiki/lib.Navigator.INavigator#msmanipulationviewsenabled)
- [msMaxTouchPoints](../wiki/lib.Navigator.INavigator#msmaxtouchpoints)
- [msPointerEnabled](../wiki/lib.Navigator.INavigator#mspointerenabled)
- [onLine](../wiki/lib.Navigator.INavigator#online)
- [permissions](../wiki/lib.Navigator.INavigator#permissions)
- [platform](../wiki/lib.Navigator.INavigator#platform)
- [plugins](../wiki/lib.Navigator.INavigator#plugins)
- [pointerEnabled](../wiki/lib.Navigator.INavigator#pointerenabled)
- [product](../wiki/lib.Navigator.INavigator#product)
- [productSub](../wiki/lib.Navigator.INavigator#productsub)
- [serviceWorker](../wiki/lib.Navigator.INavigator#serviceworker)
- [storage](../wiki/lib.Navigator.INavigator#storage)
- [userAgent](../wiki/lib.Navigator.INavigator#useragent)
- [vendor](../wiki/lib.Navigator.INavigator#vendor)
- [vendorSub](../wiki/lib.Navigator.INavigator#vendorsub)
- [webdriver](../wiki/lib.Navigator.INavigator#webdriver)

### Methods

- [confirmSiteSpecificTrackingException](../wiki/lib.Navigator.INavigator#confirmsitespecifictrackingexception)
- [confirmWebWideTrackingException](../wiki/lib.Navigator.INavigator#confirmwebwidetrackingexception)
- [getGamepads](../wiki/lib.Navigator.INavigator#getgamepads)
- [getUserMedia](../wiki/lib.Navigator.INavigator#getusermedia)
- [getVRDisplays](../wiki/lib.Navigator.INavigator#getvrdisplays)
- [javaEnabled](../wiki/lib.Navigator.INavigator#javaenabled)
- [msLaunchUri](../wiki/lib.Navigator.INavigator#mslaunchuri)
- [msSaveBlob](../wiki/lib.Navigator.INavigator#mssaveblob)
- [msSaveOrOpenBlob](../wiki/lib.Navigator.INavigator#mssaveoropenblob)
- [registerProtocolHandler](../wiki/lib.Navigator.INavigator#registerprotocolhandler)
- [removeSiteSpecificTrackingException](../wiki/lib.Navigator.INavigator#removesitespecifictrackingexception)
- [removeWebWideTrackingException](../wiki/lib.Navigator.INavigator#removewebwidetrackingexception)
- [requestMediaKeySystemAccess](../wiki/lib.Navigator.INavigator#requestmediakeysystemaccess)
- [sendBeacon](../wiki/lib.Navigator.INavigator#sendbeacon)
- [share](../wiki/lib.Navigator.INavigator#share)
- [storeSiteSpecificTrackingException](../wiki/lib.Navigator.INavigator#storesitespecifictrackingexception)
- [storeWebWideTrackingException](../wiki/lib.Navigator.INavigator#storewebwidetrackingexception)
- [unregisterProtocolHandler](../wiki/lib.Navigator.INavigator#unregisterprotocolhandler)
- [vibrate](../wiki/lib.Navigator.INavigator#vibrate)

## Constructors

### constructor

• **new INavigator**()

#### Inherited from

Navigator.constructor

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10617

## Properties

### activeVRDisplays

• `Readonly` **activeVRDisplays**: readonly `VRDisplay`[]

#### Inherited from

Navigator.activeVRDisplays

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10592

___

### appCodeName

• `Readonly` **appCodeName**: `string`

#### Inherited from

Navigator.appCodeName

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10642

___

### appName

• `Readonly` **appName**: `string`

#### Inherited from

Navigator.appName

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10643

___

### appVersion

• `Readonly` **appVersion**: `string`

#### Inherited from

Navigator.appVersion

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10644

___

### clipboard

• `Readonly` **clipboard**: `Clipboard`

#### Inherited from

Navigator.clipboard

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10593

___

### connection

• **connection**: `Object`

! experimental

#### Type declaration

| Name | Type |
| :------ | :------ |
| `downLink` | `number` |
| `downlinkMax` | `number` |
| `effectiveType` | ``"slow-2g"`` \| ``"2g"`` \| ``"3g"`` \| ``"4g"`` |
| `rtt` | `number` |
| `saveData` | `boolean` |
| `type` | ``"bluetooth"`` \| ``"cellular"`` \| ``"ethernet"`` \| ``"none"`` \| ``"wifi"`` \| ``"wimax"`` \| ``"other"`` \| ``"unknown"`` |

#### Defined in

[src/lib/Navigator.d.ts:8](https://github.com/Frank-Mayer/photon/blob/278cfd6/src/lib/Navigator.d.ts#L8)

___

### cookieEnabled

• `Readonly` **cookieEnabled**: `boolean`

#### Inherited from

Navigator.cookieEnabled

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10638

___

### credentials

• `Readonly` **credentials**: `CredentialsContainer`

#### Inherited from

Navigator.credentials

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10594

___

### doNotTrack

• `Readonly` **doNotTrack**: ``null`` \| `string`

#### Inherited from

Navigator.doNotTrack

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10595

___

### geolocation

• `Readonly` **geolocation**: `Geolocation`

#### Inherited from

Navigator.geolocation

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10596

___

### hardwareConcurrency

• `Readonly` **hardwareConcurrency**: `number`

#### Inherited from

Navigator.hardwareConcurrency

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10629

___

### language

• `Readonly` **language**: `string`

#### Inherited from

Navigator.language

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10654

___

### languages

• `Readonly` **languages**: readonly `string`[]

#### Inherited from

Navigator.languages

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10655

___

### maxTouchPoints

• `Readonly` **maxTouchPoints**: `number`

#### Inherited from

Navigator.maxTouchPoints

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10597

___

### mediaDevices

• `Readonly` **mediaDevices**: `MediaDevices`

#### Inherited from

Navigator.mediaDevices

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10598

___

### mimeTypes

• `Readonly` **mimeTypes**: `MimeTypeArray`

#### Inherited from

Navigator.mimeTypes

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10663

___

### msManipulationViewsEnabled

• `Readonly` **msManipulationViewsEnabled**: `boolean`

#### Inherited from

Navigator.msManipulationViewsEnabled

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10599

___

### msMaxTouchPoints

• `Readonly` **msMaxTouchPoints**: `number`

#### Inherited from

Navigator.msMaxTouchPoints

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10600

___

### msPointerEnabled

• `Readonly` **msPointerEnabled**: `boolean`

#### Inherited from

Navigator.msPointerEnabled

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10601

___

### onLine

• `Readonly` **onLine**: `boolean`

#### Inherited from

Navigator.onLine

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10659

___

### permissions

• `Readonly` **permissions**: `Permissions`

#### Inherited from

Navigator.permissions

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10602

___

### platform

• `Readonly` **platform**: `string`

#### Inherited from

Navigator.platform

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10645

___

### plugins

• `Readonly` **plugins**: `PluginArray`

#### Inherited from

Navigator.plugins

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10664

___

### pointerEnabled

• `Readonly` **pointerEnabled**: `boolean`

#### Inherited from

Navigator.pointerEnabled

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10603

___

### product

• `Readonly` **product**: `string`

#### Inherited from

Navigator.product

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10646

___

### productSub

• `Readonly` **productSub**: `string`

#### Inherited from

Navigator.productSub

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10647

___

### serviceWorker

• `Readonly` **serviceWorker**: `ServiceWorkerContainer`

#### Inherited from

Navigator.serviceWorker

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10604

___

### storage

• `Readonly` **storage**: `StorageManager`

#### Inherited from

Navigator.storage

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10669

___

### userAgent

• `Readonly` **userAgent**: `string`

#### Inherited from

Navigator.userAgent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10648

___

### vendor

• `Readonly` **vendor**: `string`

#### Inherited from

Navigator.vendor

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10649

___

### vendorSub

• `Readonly` **vendorSub**: `string`

#### Inherited from

Navigator.vendorSub

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10650

___

### webdriver

• `Readonly` **webdriver**: `boolean`

#### Inherited from

Navigator.webdriver

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10621

## Methods

### confirmSiteSpecificTrackingException

▸ **confirmSiteSpecificTrackingException**(`args`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `args` | `ConfirmSiteSpecificExceptionsInformation` |

#### Returns

`boolean`

#### Inherited from

Navigator.confirmSiteSpecificTrackingException

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9939

___

### confirmWebWideTrackingException

▸ **confirmWebWideTrackingException**(`args`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `args` | `ExceptionInformation` |

#### Returns

`boolean`

#### Inherited from

Navigator.confirmWebWideTrackingException

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9940

___

### getGamepads

▸ **getGamepads**(): (``null`` \| `Gamepad`)[]

#### Returns

(``null`` \| `Gamepad`)[]

#### Inherited from

Navigator.getGamepads

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10605

___

### getUserMedia

▸ **getUserMedia**(`constraints`, `successCallback`, `errorCallback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `constraints` | `MediaStreamConstraints` |
| `successCallback` | `NavigatorUserMediaSuccessCallback` |
| `errorCallback` | `NavigatorUserMediaErrorCallback` |

#### Returns

`void`

#### Inherited from

Navigator.getUserMedia

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10606

___

### getVRDisplays

▸ **getVRDisplays**(): `Promise`<`VRDisplay`[]\>

#### Returns

`Promise`<`VRDisplay`[]\>

#### Inherited from

Navigator.getVRDisplays

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10607

___

### javaEnabled

▸ **javaEnabled**(): `boolean`

#### Returns

`boolean`

#### Inherited from

Navigator.javaEnabled

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10665

___

### msLaunchUri

▸ **msLaunchUri**(`uri`, `successCallback?`, `noHandlerCallback?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `uri` | `string` |
| `successCallback?` | `MSLaunchUriCallback` |
| `noHandlerCallback?` | `MSLaunchUriCallback` |

#### Returns

`void`

#### Inherited from

Navigator.msLaunchUri

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10608

___

### msSaveBlob

▸ **msSaveBlob**(`blob`, `defaultName?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `blob` | `any` |
| `defaultName?` | `string` |

#### Returns

`boolean`

#### Inherited from

Navigator.msSaveBlob

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9837

___

### msSaveOrOpenBlob

▸ **msSaveOrOpenBlob**(`blob`, `defaultName?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `blob` | `any` |
| `defaultName?` | `string` |

#### Returns

`boolean`

#### Inherited from

Navigator.msSaveOrOpenBlob

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9838

___

### registerProtocolHandler

▸ **registerProtocolHandler**(`scheme`, `url`, `title`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `scheme` | `string` |
| `url` | `string` |
| `title` | `string` |

#### Returns

`void`

#### Inherited from

Navigator.registerProtocolHandler

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10633

___

### removeSiteSpecificTrackingException

▸ **removeSiteSpecificTrackingException**(`args`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `args` | `ExceptionInformation` |

#### Returns

`void`

#### Inherited from

Navigator.removeSiteSpecificTrackingException

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9941

___

### removeWebWideTrackingException

▸ **removeWebWideTrackingException**(`args`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `args` | `ExceptionInformation` |

#### Returns

`void`

#### Inherited from

Navigator.removeWebWideTrackingException

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9942

___

### requestMediaKeySystemAccess

▸ **requestMediaKeySystemAccess**(`keySystem`, `supportedConfigurations`): `Promise`<`MediaKeySystemAccess`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `keySystem` | `string` |
| `supportedConfigurations` | `MediaKeySystemConfiguration`[] |

#### Returns

`Promise`<`MediaKeySystemAccess`\>

#### Inherited from

Navigator.requestMediaKeySystemAccess

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10609

▸ **requestMediaKeySystemAccess**(`keySystem`, `supportedConfigurations`): `Promise`<`MediaKeySystemAccess`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `keySystem` | `string` |
| `supportedConfigurations` | `Iterable`<`MediaKeySystemConfiguration`\> |

#### Returns

`Promise`<`MediaKeySystemAccess`\>

#### Inherited from

Navigator.requestMediaKeySystemAccess

#### Defined in

node_modules/typescript/lib/lib.dom.iterable.d.ts:168

___

### sendBeacon

▸ **sendBeacon**(`url`, `data?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `data?` | ``null`` \| `BodyInit` |

#### Returns

`boolean`

#### Inherited from

Navigator.sendBeacon

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10610

___

### share

▸ **share**(`data?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data?` | `ShareData` |

#### Returns

`Promise`<`void`\>

#### Inherited from

Navigator.share

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10611

___

### storeSiteSpecificTrackingException

▸ **storeSiteSpecificTrackingException**(`args`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `args` | `StoreSiteSpecificExceptionsInformation` |

#### Returns

`void`

#### Inherited from

Navigator.storeSiteSpecificTrackingException

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9943

___

### storeWebWideTrackingException

▸ **storeWebWideTrackingException**(`args`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `args` | `StoreExceptionsInformation` |

#### Returns

`void`

#### Inherited from

Navigator.storeWebWideTrackingException

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9944

___

### unregisterProtocolHandler

▸ **unregisterProtocolHandler**(`scheme`, `url`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `scheme` | `string` |
| `url` | `string` |

#### Returns

`void`

#### Inherited from

Navigator.unregisterProtocolHandler

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10634

___

### vibrate

▸ **vibrate**(`pattern`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `pattern` | `number` \| `number`[] |

#### Returns

`boolean`

#### Inherited from

Navigator.vibrate

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10612
