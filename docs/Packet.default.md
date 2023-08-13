# Class: default

[Packet](../wiki/Packet).default

## Hierarchy

- **`default`**

  ↳ [`default`](../wiki/ServerPacket.default)

## Table of contents

### Constructors

- [constructor](../wiki/Packet.default#constructor)

### Properties

- [#data](../wiki/Packet.default##data)
- [clientTypes](../wiki/Packet.default#clienttypes)

### Accessors

- [data](../wiki/Packet.default#data)
- [dataBuffer](../wiki/Packet.default#databuffer)
- [expectedLength](../wiki/Packet.default#expectedlength)
- [isComplete](../wiki/Packet.default#iscomplete)

### Methods

- [getTypedClient](../wiki/Packet.default#gettypedclient)
- [parse](../wiki/Packet.default#parse)
- [push](../wiki/Packet.default#push)
- [parseBoolean](../wiki/Packet.default#parseboolean)
- [parseChat](../wiki/Packet.default#parsechat)
- [parseString](../wiki/Packet.default#parsestring)
- [parseUShort](../wiki/Packet.default#parseushort)
- [parseUUID](../wiki/Packet.default#parseuuid)
- [parseVarInt](../wiki/Packet.default#parsevarint)
- [split](../wiki/Packet.default#split)
- [writeBoolean](../wiki/Packet.default#writeboolean)
- [writeChat](../wiki/Packet.default#writechat)
- [writeString](../wiki/Packet.default#writestring)
- [writeUShort](../wiki/Packet.default#writeushort)
- [writeUUID](../wiki/Packet.default#writeuuid)
- [writeVarInt](../wiki/Packet.default#writevarint)

## Constructors

### constructor

• **new default**(`data?`)

Create a new packet

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `data?` | `number`[] | `[]` | Packet data |

#### Defined in

[Packet.ts:13](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L13)

## Properties

### #data

• `Private` `Readonly` **#data**: `number`[]

#### Defined in

[Packet.ts:7](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L7)

___

### clientTypes

▪ `Static` `Readonly` **clientTypes**: `TypedClientPacketStatic`[]

Packet types

#### Defined in

[Packet.ts:211](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L211)

## Accessors

### data

• `get` **data**(): `number`[]

Get packet data

#### Returns

`number`[]

#### Defined in

[Packet.ts:35](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L35)

___

### dataBuffer

• `get` **dataBuffer**(): `Buffer`

Get packet data

#### Returns

`Buffer`

#### Defined in

[Packet.ts:42](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L42)

___

### expectedLength

• `get` **expectedLength**(): `number`

#### Returns

`number`

#### Defined in

[Packet.ts:28](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L28)

___

### isComplete

• `get` **isComplete**(): `boolean`

Check if the packet is complete

The first byte in the packet is the length of the complete packet.

#### Returns

`boolean`

#### Defined in

[Packet.ts:22](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L22)

## Methods

### getTypedClient

▸ **getTypedClient**(): ``null`` \| `TypedClientPacket`

Get typed client packet

#### Returns

``null`` \| `TypedClientPacket`

#### Defined in

[Packet.ts:200](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L200)

___

### parse

▸ **parse**(): [`default`](../wiki/ParsedPacket.default)

Parse packet

#### Returns

[`default`](../wiki/ParsedPacket.default)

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

#### Defined in

[Packet.ts:51](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L51)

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

#### Defined in

[Packet.ts:89](https://github.com/arciera/server/blob/00d9467/src/Packet.ts#L89)
