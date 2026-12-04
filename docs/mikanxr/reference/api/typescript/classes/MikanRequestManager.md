---
custom_edit_url: null
---

# Class: MikanRequestManager

## Constructors

### Constructor

> **new MikanRequestManager**(): `MikanRequestManager`

#### Returns

`MikanRequestManager`

## Methods

### cancelAllRequests()

> **cancelAllRequests**(): `void`

#### Returns

`void`

***

### cancelRequest()

> **cancelRequest**(`requestId`): `MikanAPIResult`

#### Parameters

##### requestId

`number`

#### Returns

`MikanAPIResult`

***

### handleResponse()

> **handleResponse**(`responseJson`): `void`

#### Parameters

##### responseJson

`string`

#### Returns

`void`

***

### sendRequest()

> **sendRequest**(`request`): [`MikanResponseFuture`](MikanResponseFuture.md)

#### Parameters

##### request

[`MikanRequest`](MikanRequest.md)

#### Returns

[`MikanResponseFuture`](MikanResponseFuture.md)

***

### setSendFunction()

> **setSendFunction**(`sendFn`): `void`

#### Parameters

##### sendFn

((`message`) => `void`) \| `null`

#### Returns

`void`
