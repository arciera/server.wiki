# Class: default

[ServerPacket](../wiki/ServerPacket).default

## Hierarchy

- [`default`](../wiki/Packet.default)

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/ServerPacket.default#constructor)

### Properties

- [#data](../wiki/ServerPacket.default##data)
- [clientTypes](../wiki/ServerPacket.default#clienttypes)

### Accessors

- [data](../wiki/ServerPacket.default#data)
- [dataBuffer](../wiki/ServerPacket.default#databuffer)
- [expectedLength](../wiki/ServerPacket.default#expectedlength)
- [isComplete](../wiki/ServerPacket.default#iscomplete)

### Methods

- [getTypedClient](../wiki/ServerPacket.default#gettypedclient)
- [parse](../wiki/ServerPacket.default#parse)
- [push](../wiki/ServerPacket.default#push)
- [send](../wiki/ServerPacket.default#send)
- [parseBoolean](../wiki/ServerPacket.default#parseboolean)
- [parseChat](../wiki/ServerPacket.default#parsechat)
- [parseString](../wiki/ServerPacket.default#parsestring)
- [parseUShort](../wiki/ServerPacket.default#parseushort)
- [parseUUID](../wiki/ServerPacket.default#parseuuid)
- [parseVarInt](../wiki/ServerPacket.default#parsevarint)
- [split](../wiki/ServerPacket.default#split)
- [writeBoolean](../wiki/ServerPacket.default#writeboolean)
- [writeChat](../wiki/ServerPacket.default#writechat)
- [writeString](../wiki/ServerPacket.default#writestring)
- [writeUShort](../wiki/ServerPacket.default#writeushort)
- [writeUUID](../wiki/ServerPacket.default#writeuuid)
- [writeVarInt](../wiki/ServerPacket.default#writevarint)

## Constructors

### constructor

• `Protected` **new default**(`data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Buffer` |

#### Overrides

[default](../wiki/Packet.default).[constructor](../wiki/Packet.default#constructor)

#### Defined in

[ServerPacket.ts:6](https://github.com/arciera/server/blob/00d9467/src/ServerPacket.ts#L6)

## Properties

### #data

• `Private` `Readonly` **#data**: `number`[]

#### Inherited from

[default](../wiki/Packet.default).[#data](../wiki/Packet.default##data)

#### Defined in

[Packet.ts:7](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L7)

___

### clientTypes

▪ `Static` `Readonly` **clientTypes**: `TypedClientPacketStatic`[]

Packet types

#### Inherited from

[default](../wiki/Packet.default).[clientTypes](../wiki/Packet.default#clienttypes)

#### Defined in

[Packet.ts:211](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L211)

## Accessors

### data

• `get` **data**(): `number`[]

Get packet data

#### Returns

`number`[]

#### Inherited from

Packet.data

#### Defined in

[Packet.ts:35](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L35)

___

### dataBuffer

• `get` **dataBuffer**(): `Buffer`

Get packet data

#### Returns

`Buffer`

#### Inherited from

Packet.dataBuffer

#### Defined in

[Packet.ts:42](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L42)

___

### expectedLength

• `get` **expectedLength**(): `number`

#### Returns

`number`

#### Inherited from

Packet.expectedLength

#### Defined in

[Packet.ts:28](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L28)

___

### isComplete

• `get` **isComplete**(): `boolean`

Check if the packet is complete

The first byte in the packet is the length of the complete packet.

#### Returns

`boolean`

#### Inherited from

Packet.isComplete

#### Defined in

[Packet.ts:22](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L22)

## Methods

### getTypedClient

▸ **getTypedClient**(): ``null`` \| `TypedClientPacket`

Get typed client packet

#### Returns

``null`` \| `TypedClientPacket`

#### Inherited from

[default](../wiki/Packet.default).[getTypedClient](../wiki/Packet.default#gettypedclient)

#### Defined in

[Packet.ts:200](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L200)

___

### parse

▸ **parse**(): [`default`](../wiki/ParsedPacket.default)

Parse packet

#### Returns

[`default`](../wiki/ParsedPacket.default)

#### Inherited from

[default](../wiki/Packet.default).[parse](../wiki/Packet.default#parse)

#### Defined in

[Packet.ts:59](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L59)

___

### push

▸ **push**(`data`): `boolean`

Push data to packet

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `number` |

#### Returns

`boolean`

whether the packet is complete

#### Inherited from

[default](../wiki/Packet.default).[push](../wiki/Packet.default#push)

#### Defined in

[Packet.ts:51](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L51)

___

### send

▸ **send**(`connection`): `Promise`<`void`\>

Send packet to a connection

#### Parameters

| Name | Type |
| :------ | :------ |
| `connection` | [`default`](../wiki/Connection.default) |

#### Returns

`Promise`<`void`\>

#### Defined in

[ServerPacket.ts:14](https://github.com/arciera/server/blob/00d9467/src/ServerPacket.ts#L14)

___

### parseBoolean

▸ `Static` **parseBoolean**(`buffer`): `boolean`

Parse boolean

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |

#### Returns

`boolean`

#### Inherited from

[default](../wiki/Packet.default).[parseBoolean](../wiki/Packet.default#parseboolean)

#### Defined in

[Packet.ts:135](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L135)

___

### parseChat

▸ `Static` **parseChat**(`buffer`): `ChatComponent`

Parse chat

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |

#### Returns

`ChatComponent`

#### Inherited from

[default](../wiki/Packet.default).[parseChat](../wiki/Packet.default#parsechat)

#### Defined in

[Packet.ts:185](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L185)

___

### parseString

▸ `Static` **parseString**(`buffer`): `string`

Parse String (n)

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |

#### Returns

`string`

#### Inherited from

[default](../wiki/Packet.default).[parseString](../wiki/Packet.default#parsestring)

#### Defined in

[Packet.ts:115](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L115)

___

### parseUShort

▸ `Static` **parseUShort**(`buffer`): `number`

Parse Unsigned Short

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |

#### Returns

`number`

#### Inherited from

[default](../wiki/Packet.default).[parseUShort](../wiki/Packet.default#parseushort)

#### Defined in

[Packet.ts:167](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L167)

___

### parseUUID

▸ `Static` **parseUUID**(`buffer`): `string`

Parse UUID

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |

#### Returns

`string`

#### Inherited from

[default](../wiki/Packet.default).[parseUUID](../wiki/Packet.default#parseuuid)

#### Defined in

[Packet.ts:151](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L151)

___

### parseVarInt

▸ `Static` **parseVarInt**(`buffer`): `number`

Parse VarInt

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |

#### Returns

`number`

#### Inherited from

[default](../wiki/Packet.default).[parseVarInt](../wiki/Packet.default#parsevarint)

#### Defined in

[Packet.ts:67](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L67)

___

### split

▸ `Static` **split**(`buffer`, `splitByte`): `Buffer`[]

Split buffer

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |
| `splitByte` | `number` |

#### Returns

`Buffer`[]

#### Inherited from

[default](../wiki/Packet.default).[split](../wiki/Packet.default#split)

#### Defined in

[Packet.ts:219](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L219)

___

### writeBoolean

▸ `Static` **writeBoolean**(`value`): `Buffer`

Write boolean

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `boolean` |

#### Returns

`Buffer`

#### Inherited from

[default](../wiki/Packet.default).[writeBoolean](../wiki/Packet.default#writeboolean)

#### Defined in

[Packet.ts:143](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L143)

___

### writeChat

▸ `Static` **writeChat**(`value`): `Buffer`

Write chat

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `ChatComponent` |

#### Returns

`Buffer`

#### Inherited from

[default](../wiki/Packet.default).[writeChat](../wiki/Packet.default#writechat)

#### Defined in

[Packet.ts:193](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L193)

___

### writeString

▸ `Static` **writeString**(`value`): `Buffer`

Write String (n)

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` |

#### Returns

`Buffer`

#### Inherited from

[default](../wiki/Packet.default).[writeString](../wiki/Packet.default#writestring)

#### Defined in

[Packet.ts:126](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L126)

___

### writeUShort

▸ `Static` **writeUShort**(`value`): `Buffer`

Write Unsigned Short

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`Buffer`

#### Inherited from

[default](../wiki/Packet.default).[writeUShort](../wiki/Packet.default#writeushort)

#### Defined in

[Packet.ts:175](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L175)

___

### writeUUID

▸ `Static` **writeUUID**(`value`): `Buffer`

Write UUID

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` |

#### Returns

`Buffer`

#### Inherited from

[default](../wiki/Packet.default).[writeUUID](../wiki/Packet.default#writeuuid)

#### Defined in

[Packet.ts:159](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L159)

___

### writeVarInt

▸ `Static` **writeVarInt**(`value`): `Buffer`

Write VarInt

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`Buffer`

#### Inherited from

[default](../wiki/Packet.default).[writeVarInt](../wiki/Packet.default#writevarint)

#### Defined in

[Packet.ts:89](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L89)
