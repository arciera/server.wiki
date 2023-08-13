# Class: default

[Connection](../wiki/Connection).default

A TCP socket connection to the server.

## Table of contents

### Constructors

- [constructor](../wiki/Connection.default#constructor)

### Properties

- [#state](../wiki/Connection.default##state)
- [id](../wiki/Connection.default#id)
- [server](../wiki/Connection.default#server)
- [socket](../wiki/Connection.default#socket)

### Accessors

- [connected](../wiki/Connection.default#connected)
- [state](../wiki/Connection.default#state)

### Methods

- [disconnect](../wiki/Connection.default#disconnect)

## Constructors

### constructor

• **new default**(`socket`, `server`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `socket` | `Socket` |
| `server` | [`default`](../wiki/Server.default) |

#### Defined in

[Connection.ts:45](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L45)

## Properties

### #state

• `Private` **#state**: [`State`](../wiki/Connection.default.State) = `Connection.State.NONE`

The state of the connection.

#### Defined in

[Connection.ts:25](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L25)

___

### id

• `Readonly` **id**: `string`

A unique identifier for this connection.

#### Defined in

[Connection.ts:13](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L13)

___

### server

• `Readonly` **server**: [`default`](../wiki/Server.default)

The server to which this connection belongs.

#### Defined in

[Connection.ts:21](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L21)

___

### socket

• `Readonly` **socket**: `Socket`

The TCP socket for this connection.

#### Defined in

[Connection.ts:17](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L17)

## Accessors

### connected

• `get` **connected**(): `boolean`

Whether this connection is connected (i.e. it can send and receive data).

#### Returns

`boolean`

#### Defined in

[Connection.ts:76](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L76)

___

### state

• `get` **state**(): [`State`](../wiki/Connection.default.State)

The state of the connection.

#### Returns

[`State`](../wiki/Connection.default.State)

#### Defined in

[Connection.ts:30](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L30)

## Methods

### disconnect

▸ **disconnect**(`reason?`): `Promise`<`boolean`\>

Disconnect this connection.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `reason?` | `string` | The reason for the disconnect. |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[Connection.ts:69](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L69)
