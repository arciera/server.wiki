# Class: default

[ConnectionPool](../wiki/ConnectionPool).default

## Table of contents

### Constructors

- [constructor](../wiki/ConnectionPool.default#constructor)

### Properties

- [connections](../wiki/ConnectionPool.default#connections)

### Methods

- [add](../wiki/ConnectionPool.default#add)
- [disconnect](../wiki/ConnectionPool.default#disconnect)
- [disconnectAll](../wiki/ConnectionPool.default#disconnectall)
- [get](../wiki/ConnectionPool.default#get)

## Constructors

### constructor

• **new default**()

## Properties

### connections

• `Private` `Readonly` **connections**: [`default`](../wiki/Connection.default)[] = `[]`

#### Defined in

[ConnectionPool.ts:6](https://github.com/arciera/server/blob/00d9467/src/ConnectionPool.ts#L6)

## Methods

### add

▸ **add**(`connection`): `void`

Add a connection to the pool

#### Parameters

| Name | Type |
| :------ | :------ |
| `connection` | [`default`](../wiki/Connection.default) |

#### Returns

`void`

#### Defined in

[ConnectionPool.ts:12](https://github.com/arciera/server/blob/00d9467/src/ConnectionPool.ts#L12)

___

### disconnect

▸ **disconnect**(`id`, `reason?`): `Promise`<`boolean`\>

Disconnect a connection

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | The ID of the connection to disconnect |
| `reason?` | `string` | The reason for the disconnect |

#### Returns

`Promise`<`boolean`\>

Whether the connection was found and disconnected

#### Defined in

[ConnectionPool.ts:43](https://github.com/arciera/server/blob/00d9467/src/ConnectionPool.ts#L43)

___

### disconnectAll

▸ **disconnectAll**(`reason?`): `Promise`<`boolean`\>

Disconnect all connections

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `reason?` | `string` | The reason for the disconnect |

#### Returns

`Promise`<`boolean`\>

Whether all connections disconnected successfully

#### Defined in

[ConnectionPool.ts:30](https://github.com/arciera/server/blob/00d9467/src/ConnectionPool.ts#L30)

___

### get

▸ **get**(`id`): ``null`` \| [`default`](../wiki/Connection.default)

Get connection by ID

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | The ID of the connection to get |

#### Returns

``null`` \| [`default`](../wiki/Connection.default)

#### Defined in

[ConnectionPool.ts:21](https://github.com/arciera/server/blob/00d9467/src/ConnectionPool.ts#L21)
