# Class: default

[ParsedPacket](../wiki/ParsedPacket).default

## Table of contents

### Constructors

- [constructor](../wiki/ParsedPacket.default#constructor)

### Properties

- [id](../wiki/ParsedPacket.default#id)
- [length](../wiki/ParsedPacket.default#length)
- [packet](../wiki/ParsedPacket.default#packet)
- [packetData](../wiki/ParsedPacket.default#packetdata)

### Accessors

- [packetBuffer](../wiki/ParsedPacket.default#packetbuffer)

### Methods

- [getBoolean](../wiki/ParsedPacket.default#getboolean)
- [getString](../wiki/ParsedPacket.default#getstring)
- [getUShort](../wiki/ParsedPacket.default#getushort)
- [getUUID](../wiki/ParsedPacket.default#getuuid)
- [getVarInt](../wiki/ParsedPacket.default#getvarint)
- [isOutOfRange](../wiki/ParsedPacket.default#isoutofrange)

## Constructors

### constructor

• **new default**(`packet`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `packet` | [`default`](../wiki/Packet.default) |

#### Defined in

[ParsedPacket.ts:13](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L13)

## Properties

### id

• `Readonly` **id**: ``null`` \| `number`

#### Defined in

[ParsedPacket.ts:11](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L11)

___

### length

• `Readonly` **length**: ``null`` \| `number`

#### Defined in

[ParsedPacket.ts:10](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L10)

___

### packet

• `Readonly` **packet**: [`default`](../wiki/Packet.default)

#### Defined in

[ParsedPacket.ts:4](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L4)

___

### packetData

• `Private` `Readonly` **packetData**: `number`[]

#### Defined in

[ParsedPacket.ts:5](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L5)

## Accessors

### packetBuffer

• `Private` `get` **packetBuffer**(): `Buffer`

#### Returns

`Buffer`

#### Defined in

[ParsedPacket.ts:6](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L6)

## Methods

### getBoolean

▸ **getBoolean**(`index?`): ``null`` \| `boolean`

Parse Boolean
After parsing, the buffer will be sliced

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `index?` | `number` | `0` | Index in the packet |

#### Returns

``null`` \| `boolean`

#### Defined in

[ParsedPacket.ts:64](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L64)

___

### getString

▸ **getString**(`index?`): ``null`` \| `string`

Parse String (n)
After parsing, the buffer will be sliced

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `index?` | `number` | `0` | Index in the packet |

#### Returns

``null`` \| `string`

#### Defined in

[ParsedPacket.ts:47](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L47)

___

### getUShort

▸ **getUShort**(`index?`): ``null`` \| `number`

Parse Unsigned Short
After parsing, the buffer will be sliced

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `index?` | `number` | `0` | Index in the packet |

#### Returns

``null`` \| `number`

#### Defined in

[ParsedPacket.ts:90](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L90)

___

### getUUID

▸ **getUUID**(`index?`): ``null`` \| `string`

Parse UUID
After parsing, the buffer will be sliced

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `index?` | `number` | `0` | Index in the packet |

#### Returns

``null`` \| `string`

#### Defined in

[ParsedPacket.ts:77](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L77)

___

### getVarInt

▸ **getVarInt**(`index?`): ``null`` \| `number`

Parse VarInt
After parsing, the buffer will be sliced

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `index?` | `number` | `0` | Index in the packet |

#### Returns

``null`` \| `number`

#### Defined in

[ParsedPacket.ts:34](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L34)

___

### isOutOfRange

▸ `Private` **isOutOfRange**(`index`): `boolean`

Check if buffer index is out of range

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`boolean`

#### Defined in

[ParsedPacket.ts:24](https://github.com/arciera/server/blob/00d9467/src/ParsedPacket.ts#L24)
