---
custom_edit_url: null
---

# Class: MikanClient

## Constructors

### Constructor

> **new MikanClient**(`options?`): `MikanClient`

#### Parameters

##### options?

[`MikanClientOptions`](../interfaces/MikanClientOptions.md) = `{}`

#### Returns

`MikanClient`

## Accessors

### events

#### Get Signature

> **get** **events**(): [`MikanEventManager`](MikanEventManager.md)

##### Returns

[`MikanEventManager`](MikanEventManager.md)

***

### httpBaseUrl

#### Get Signature

> **get** **httpBaseUrl**(): `string`

Base URL of the server's HTTP endpoint, empty until a MikanConnectedEvent
with a nonzero httpPort arrives. Join with a component's geometry_url.

##### Returns

`string`

## Methods

### connect()

> **connect**(): `Promise`\<`MikanAPIResult`\>

#### Returns

`Promise`\<`MikanAPIResult`\>

***

### createClientInfo()

> **createClientInfo**(`engineName?`, `engineVersion?`, `applicationName?`, `applicationVersion?`, `xrDeviceName?`): `MikanClientInfo`

#### Parameters

##### engineName?

`string` = `'Electron'`

##### engineVersion?

`string` = `'1.0.0'`

##### applicationName?

`string` = `'MikanXR'`

##### applicationVersion?

`string` = `'1.0.0'`

##### xrDeviceName?

`string` = `'Unknown'`

#### Returns

`MikanClientInfo`

***

### disconnect()

> **disconnect**(): `MikanAPIResult`

#### Returns

`MikanAPIResult`

***

### getClientAPIVersion()

> **getClientAPIVersion**(): `number`

#### Returns

`number`

***

### getClientUniqueID()

> **getClientUniqueID**(): `string`

#### Returns

`string`

***

### getIsConnected()

> **getIsConnected**(): `boolean`

#### Returns

`boolean`

***

### getIsInitialized()

> **getIsInitialized**(): `boolean`

#### Returns

`boolean`

***

### initialize()

> **initialize**(`minLogLevel?`): `MikanAPIResult`

#### Parameters

##### minLogLevel?

`MikanLogLevel` = `MikanLogLevel.Info`

#### Returns

`MikanAPIResult`

***

### offPropertyUpdate()

> **offPropertyUpdate**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### onAnchorListUpdate()

> **onAnchorListUpdate**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### onAnchorNameUpdate()

> **onAnchorNameUpdate**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### onAnchorPoseUpdate()

> **onAnchorPoseUpdate**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### onAnyEvent()

> **onAnyEvent**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### onAppStageChanged()

> **onAppStageChanged**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### onConnected()

> **onConnected**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### onDisconnected()

> **onDisconnected**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### onPropertyUpdate()

> **onPropertyUpdate**(`listener`): `this`

#### Parameters

##### listener

(`event`) => `void`

#### Returns

`this`

***

### sendRequest()

> **sendRequest**(`request`): [`MikanResponseFuture`](MikanResponseFuture.md)

#### Parameters

##### request

[`MikanRequest`](MikanRequest.md)

#### Returns

[`MikanResponseFuture`](MikanResponseFuture.md)

***

### setLogCallback()

> **setLogCallback**(`callback`): `void`

#### Parameters

##### callback

[`MikanLogCallback`](../type-aliases/MikanLogCallback.md)

#### Returns

`void`

***

### shutdown()

> **shutdown**(): `void`

#### Returns

`void`
