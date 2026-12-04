---
custom_edit_url: null
---

# Class: MikanResponseFuture

## Constructors

### Constructor

> **new MikanResponseFuture**(`promise`, `requestId`): `MikanResponseFuture`

#### Parameters

##### promise

`Promise`\<[`MikanResponse`](MikanResponse.md)\>

##### requestId

`number`

#### Returns

`MikanResponseFuture`

## Methods

### await()

> **await**(): `Promise`\<[`MikanResponse`](MikanResponse.md)\>

#### Returns

`Promise`\<[`MikanResponse`](MikanResponse.md)\>

***

### catch()

> **catch**\<`TResult`\>(`onrejected?`): `Promise`\<[`MikanResponse`](MikanResponse.md) \| `TResult`\>

#### Type Parameters

##### TResult

`TResult` = `never`

#### Parameters

##### onrejected?

((`reason`) => `TResult` \| `PromiseLike`\<`TResult`\>) \| `null`

#### Returns

`Promise`\<[`MikanResponse`](MikanResponse.md) \| `TResult`\>

***

### getRequestId()

> **getRequestId**(): `number`

#### Returns

`number`

***

### getResponse()

> **getResponse**(): `Promise`\<[`MikanResponse`](MikanResponse.md)\>

#### Returns

`Promise`\<[`MikanResponse`](MikanResponse.md)\>

***

### isValid()

> **isValid**(): `boolean`

#### Returns

`boolean`

***

### then()

> **then**\<`TResult1`, `TResult2`\>(`onfulfilled?`, `onrejected?`): `Promise`\<`TResult1` \| `TResult2`\>

#### Type Parameters

##### TResult1

`TResult1` = [`MikanResponse`](MikanResponse.md)

##### TResult2

`TResult2` = `never`

#### Parameters

##### onfulfilled?

((`value`) => `TResult1` \| `PromiseLike`\<`TResult1`\>) \| `null`

##### onrejected?

((`reason`) => `TResult2` \| `PromiseLike`\<`TResult2`\>) \| `null`

#### Returns

`Promise`\<`TResult1` \| `TResult2`\>
