---
custom_edit_url: null
---

# Class: MikanRequest

The bases of every request, response and event. The JSON-RPC envelope carries their members
rather than the struct's own JSON, so these are written here instead of generated: none of
their members is a wire field, so none of them carries __serializationMetadata.

The generated subclasses stamp their class name into the type name member on construction,
and that name is what TypeRegistry creates each one by.

## Constructors

### Constructor

> **new MikanRequest**(): `MikanRequest`

#### Returns

`MikanRequest`

## Properties

### requestId

> **requestId**: `number` = `-1`

***

### requestTypeName

> **requestTypeName**: `string` = `''`

***

### responseTypeName

> `readonly` `static` **responseTypeName**: `string` = `'MikanResponse'`
