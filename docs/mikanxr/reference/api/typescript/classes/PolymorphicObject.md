---
custom_edit_url: null
---

# Class: PolymorphicObject

Container for polymorphic object instances
Stores a runtime type ID and the actual object instance

## Constructors

### Constructor

> **new PolymorphicObject**(`instance?`, `className?`): `PolymorphicObject`

#### Parameters

##### instance?

[`PolymorphicStruct`](PolymorphicStruct.md)

##### className?

`string`

#### Returns

`PolymorphicObject`

## Accessors

### instance

#### Get Signature

> **get** **instance**(): [`PolymorphicStruct`](PolymorphicStruct.md) \| `null`

##### Returns

[`PolymorphicStruct`](PolymorphicStruct.md) \| `null`

***

### runtimeClassName

#### Get Signature

> **get** **runtimeClassName**(): `string`

##### Returns

`string`

## Methods

### setInstance()

> **setInstance**(`instance`, `className`): `void`

#### Parameters

##### instance

[`PolymorphicStruct`](PolymorphicStruct.md)

##### className

`string`

#### Returns

`void`

***

### toJSON()

> **toJSON**(): `any`

#### Returns

`any`

***

### fromJSON()

> `static` **fromJSON**(`json`): `PolymorphicObject`

#### Parameters

##### json

`any`

#### Returns

`PolymorphicObject`
