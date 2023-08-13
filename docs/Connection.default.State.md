# Enumeration: State

[Connection](../wiki/Connection).[default](../wiki/Connection.default).State

Connection state

## Table of contents

### Enumeration Members

- [LOGIN](../wiki/Connection.default.State#login)
- [NONE](../wiki/Connection.default.State#none)
- [PLAY](../wiki/Connection.default.State#play)
- [STATUS](../wiki/Connection.default.State#status)

## Enumeration Members

### LOGIN

• **LOGIN** = ``2``

Login state

Player is connecting to the server

#### Defined in

[Connection.ts:103](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L103)

___

### NONE

• **NONE** = ``0``

None / unknown

#### Defined in

[Connection.ts:89](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L89)

___

### PLAY

• **PLAY** = ``3``

Play state

Player is online and communicating game data

#### Defined in

[Connection.ts:110](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L110)

___

### STATUS

• **STATUS** = ``1``

Status state

Sender is checking server status

#### Defined in

[Connection.ts:96](https://github.com/arciera/server/blob/00d9467/src/Connection.ts#L96)
