# Class: default

[Config](../wiki/Config).default

## Table of contents

### Constructors

- [constructor](../wiki/Config.default#constructor)

### Properties

- [port](../wiki/Config.default#port)
- [shutdownKickReason](../wiki/Config.default#shutdownkickreason)

### Methods

- [fromFile](../wiki/Config.default#fromfile)

## Constructors

### constructor

• **new default**()

## Properties

### port

• **port**: `number` = `25565`

#### Defined in

[Config.ts:5](https://github.com/arciera/server/blob/00d9467/src/Config.ts#L5)

___

### shutdownKickReason

• **shutdownKickReason**: `string` = `"Server closed"`

Kick reason for when the server is shutting down

#### Defined in

[Config.ts:10](https://github.com/arciera/server/blob/00d9467/src/Config.ts#L10)

## Methods

### fromFile

▸ `Static` **fromFile**(`file`): `Promise`<[`default`](../wiki/Config.default)\>

Get a Config instance from a json file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `file` | `string` | The file to read from |

#### Returns

`Promise`<[`default`](../wiki/Config.default)\>

a promise that resolves to a Config instance

#### Defined in

[Config.ts:17](https://github.com/arciera/server/blob/00d9467/src/Config.ts#L17)
