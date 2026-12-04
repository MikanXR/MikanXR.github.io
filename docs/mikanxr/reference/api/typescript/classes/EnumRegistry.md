---
custom_edit_url: null
---

# Class: EnumRegistry

Registry for TypeScript enum types, enabling string-name ↔ integer-value conversion
during serialization/deserialization.

## Constructors

### Constructor

> **new EnumRegistry**(): `EnumRegistry`

#### Returns

`EnumRegistry`

## Methods

### get()

> `static` **get**(`name`): `any`

#### Parameters

##### name

`string`

#### Returns

`any`

***

### getOptions()

> `static` **getOptions**(`enumTypeName`): `object`[]

Returns all options for a registered enum as label/value pairs.
Filters out the reverse-mapping entries that TypeScript numeric enums generate.

#### Parameters

##### enumTypeName

`string`

#### Returns

`object`[]

***

### has()

> `static` **has**(`name`): `boolean`

#### Parameters

##### name

`string`

#### Returns

`boolean`

***

### intToString()

> `static` **intToString**(`enumTypeName`, `intValue`): `string` \| `null`

Convert an integer enum value (e.g. 0) back to its string key (e.g. "NONE").
Returns null if the enum type is unknown or the value is not found.

#### Parameters

##### enumTypeName

`string`

##### intValue

`number`

#### Returns

`string` \| `null`

***

### register()

> `static` **register**(`name`, `enumObj`): `void`

#### Parameters

##### name

`string`

##### enumObj

`any`

#### Returns

`void`

***

### stringToInt()

> `static` **stringToInt**(`enumTypeName`, `stringValue`): `number` \| `null`

Convert a string enum key (e.g. "NONE") to its integer value (e.g. 0).
Returns null if the enum type is unknown or the key is not found.

#### Parameters

##### enumTypeName

`string`

##### stringValue

`string`

#### Returns

`number` \| `null`
