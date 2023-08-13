# Class: default

[Server](../wiki/Server).default

## Hierarchy

- `default`<`ServerEvents`, `this`\>

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/Server.default#constructor)

### Properties

- [config](../wiki/Server.default#config)
- [connections](../wiki/Server.default#connections)
- [logger](../wiki/Server.default#logger)
- [server](../wiki/Server.default#server)
- [path](../wiki/Server.default#path)

### Accessors

- [isRunning](../wiki/Server.default#isrunning)

### Methods

- [addListener](../wiki/Server.default#addlistener)
- [emit](../wiki/Server.default#emit)
- [eventNames](../wiki/Server.default#eventnames)
- [getMaxListeners](../wiki/Server.default#getmaxlisteners)
- [listenerCount](../wiki/Server.default#listenercount)
- [listeners](../wiki/Server.default#listeners)
- [off](../wiki/Server.default#off)
- [on](../wiki/Server.default#on)
- [onConnection](../wiki/Server.default#onconnection)
- [once](../wiki/Server.default#once)
- [prependListener](../wiki/Server.default#prependlistener)
- [prependOnceListener](../wiki/Server.default#prependoncelistener)
- [rawListeners](../wiki/Server.default#rawlisteners)
- [removeAllListeners](../wiki/Server.default#removealllisteners)
- [removeListener](../wiki/Server.default#removelistener)
- [setMaxListeners](../wiki/Server.default#setmaxlisteners)
- [start](../wiki/Server.default#start)
- [stop](../wiki/Server.default#stop)

## Constructors

### constructor

• **new default**(`config`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`default`](../wiki/Config.default) |

#### Overrides

(EventEmitter as new () &#x3D;\&gt; TypedEventEmitter&lt;ServerEvents\&gt;).constructor

#### Defined in

[Server.ts:75](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L75)

## Properties

### config

• `Readonly` **config**: [`default`](../wiki/Config.default)

#### Defined in

[Server.ts:73](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L73)

___

### connections

• `Readonly` **connections**: [`default`](../wiki/ConnectionPool.default)

#### Defined in

[Server.ts:70](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L70)

___

### logger

• `Readonly` **logger**: [`default`](../wiki/Logger.default)

#### Defined in

[Server.ts:69](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L69)

___

### server

• `Private` `Readonly` **server**: `Server`

#### Defined in

[Server.ts:68](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L68)

___

### path

▪ `Static` `Readonly` **path**: `string`

#### Defined in

[Server.ts:72](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L72)

## Accessors

### isRunning

• `get` **isRunning**(): `boolean`

#### Returns

`boolean`

#### Defined in

[Server.ts:99](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L99)

## Methods

### addListener

▸ **addListener**<`E`\>(`event`, `listener`): [`default`](../wiki/Server.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |
| `listener` | `ServerEvents`[`E`] |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).addListener

#### Defined in

[types/TypedEventEmitter.ts:6](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L6)

___

### emit

▸ **emit**<`E`\>(`event`, `...args`): `boolean`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |
| `...args` | `Parameters`<`ServerEvents`[`E`]\> |

#### Returns

`boolean`

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).emit

#### Defined in

[types/TypedEventEmitter.ts:16](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L16)

___

### eventNames

▸ **eventNames**(): (`string` \| `symbol`)[]

#### Returns

(`string` \| `symbol`)[]

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).eventNames

#### Defined in

[types/TypedEventEmitter.ts:18](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L18)

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

#### Returns

`number`

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).getMaxListeners

#### Defined in

[types/TypedEventEmitter.ts:23](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L23)

___

### listenerCount

▸ **listenerCount**<`E`\>(`event`): `number`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |

#### Returns

`number`

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).listenerCount

#### Defined in

[types/TypedEventEmitter.ts:21](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L21)

___

### listeners

▸ **listeners**<`E`\>(`event`): `ServerEvents`[`E`][]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |

#### Returns

`ServerEvents`[`E`][]

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).listeners

#### Defined in

[types/TypedEventEmitter.ts:20](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L20)

___

### off

▸ **off**<`E`\>(`event`, `listener`): [`default`](../wiki/Server.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |
| `listener` | `ServerEvents`[`E`] |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).off

#### Defined in

[types/TypedEventEmitter.ts:12](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L12)

___

### on

▸ **on**<`E`\>(`event`, `listener`): [`default`](../wiki/Server.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |
| `listener` | `ServerEvents`[`E`] |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).on

#### Defined in

[types/TypedEventEmitter.ts:7](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L7)

___

### onConnection

▸ `Private` **onConnection**(`socket`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `socket` | `Socket` |

#### Returns

`void`

#### Defined in

[Server.ts:103](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L103)

___

### once

▸ **once**<`E`\>(`event`, `listener`): [`default`](../wiki/Server.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |
| `listener` | `ServerEvents`[`E`] |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).once

#### Defined in

[types/TypedEventEmitter.ts:8](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L8)

___

### prependListener

▸ **prependListener**<`E`\>(`event`, `listener`): [`default`](../wiki/Server.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |
| `listener` | `ServerEvents`[`E`] |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).prependListener

#### Defined in

[types/TypedEventEmitter.ts:9](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L9)

___

### prependOnceListener

▸ **prependOnceListener**<`E`\>(`event`, `listener`): [`default`](../wiki/Server.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |
| `listener` | `ServerEvents`[`E`] |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).prependOnceListener

#### Defined in

[types/TypedEventEmitter.ts:10](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L10)

___

### rawListeners

▸ **rawListeners**<`E`\>(`event`): `ServerEvents`[`E`][]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |

#### Returns

`ServerEvents`[`E`][]

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).rawListeners

#### Defined in

[types/TypedEventEmitter.ts:19](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L19)

___

### removeAllListeners

▸ **removeAllListeners**<`E`\>(`event?`): [`default`](../wiki/Server.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `E` |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).removeAllListeners

#### Defined in

[types/TypedEventEmitter.ts:13](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L13)

___

### removeListener

▸ **removeListener**<`E`\>(`event`, `listener`): [`default`](../wiki/Server.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends keyof `ServerEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `E` |
| `listener` | `ServerEvents`[`E`] |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).removeListener

#### Defined in

[types/TypedEventEmitter.ts:14](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L14)

___

### setMaxListeners

▸ **setMaxListeners**(`maxListeners`): [`default`](../wiki/Server.default)

#### Parameters

| Name | Type |
| :------ | :------ |
| `maxListeners` | `number` |

#### Returns

[`default`](../wiki/Server.default)

#### Inherited from

(EventEmitter as new () =\> TypedEventEmitter<ServerEvents\>).setMaxListeners

#### Defined in

[types/TypedEventEmitter.ts:24](https://github.com/arciera/server/blob/00d9467/src/types/TypedEventEmitter.ts#L24)

___

### start

▸ **start**(): `void`

#### Returns

`void`

#### Defined in

[Server.ts:80](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L80)

___

### stop

▸ **stop**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[Server.ts:85](https://github.com/arciera/server/blob/00d9467/src/Server.ts#L85)
