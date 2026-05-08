# Object description

The `DB` object centralizes database connection access.

The object is used with one manager function block and connection request function blocks.

Without this object, each database requester must be manually centralized with dedicated cases.
## Block diagram

```mermaid
%%{
    init: {
        'theme':'neutral',
        'class': {
          'hideEmptyMembersBox': 'true'
        }
    }
}%%

classDiagram


class DB_Manager
DB_Manager: ⇥ BOOL Enabled
DB_Manager: ⇥ STRING[32] Name
DB_Manager: ↦ WORD ErrorID
DB_Manager: ⇆ MyDB(OBJ\DB\BASE)

class DB_Connect_WithMgr
DB_Connect_WithMgr: ⇥ BOOL Request
DB_Connect_WithMgr: ↦ BOOL Connected
DB_Connect_WithMgr: ↦ BOOL OtherRequest
DB_Connect_WithMgr: ⇆ MyDB(OBJ\DB\BASE)

class DB_Close_WithMgr
DB_Close_WithMgr: ⇥ BOOL Request
DB_Close_WithMgr: ↦ BOOL Disconnected
DB_Close_WithMgr: ⇆ MyDB(OBJ\DB\BASE)


DB_Manager <..> DB
DB <-- DB_Connect_WithMgr
DB <-- DB_Close_WithMgr
```

## Precautions for Correct Use

Only one `DB_Manager` must be used for the same DB object.

The connection name must match the connection defined in Sysmac Studio DB Connection settings.

## Structure

```text
DB
├── Cmd
│       ├── Request (BOOL)                 Connection is requested
│       ├── Need_DB (BOOL)                 Connection is requested, but already busy
│       ├── Close (BOOL)                   Connection can be closed
│       ├── Done (BOOL)                    Handshake of done given by a function
│       └── GetStatus (BOOL)               Get status of DB
├── Sta
│       ├── Enabled (BOOL)                 Connection is used
│       ├── Ready (BOOL)                   Connection is ready to work
│       ├── Connected (BOOL)               Connected to DB
│       ├── Closed (BOOL)                  Unconnected to DB
│       ├── Done (BOOL)                    Connection request is done
│       ├── Need_DB (BOOL)                 Another DB Connection is requested
│       ├── Id (UINT)                      Instance ID of current connection
│       ├── Connection (_sDBC_CONNECTION_STATUS) Connection status
│       └── Service (_sDBC_SERVICE_STATUS) Service status
├── Msg
│       ├── TooMuchMgr (BOOL)              More then one manager are instantiated
│       ├── TooMuchDB (BOOL)               More then one DB manager are instantiated
│       └── TooMuchCfg (BOOL)              Too much config are used - You need to increase the array size
├── Nb_Connection (UINT)                   Number of object requesting DB
└── DBConnection (DWORD)                   Connection ID
```

## Enum

No enum.

***

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| DB_Manager | Manage centralized DB connection |
| DB_Connect_WithMgr | Open a DB connection through the manager |
| DB_Close_WithMgr | Close a DB connection through the manager |

***

## DB_Manager

Manage the database connection through one centralized DB object.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    DB_Manager:2
    MyDB:2
    Enabled:1 ENO:1
    Name:1 ErrorID:1
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|------|--------|-----------|---------|
| ENO | Output | BOOL |  |
| MyDB | In/Out | OBJ\DB\BASE | DB |
| Enabled | Input | BOOL | Enable DB |
| Name | Input | STRING[32] | Name of the connection (In Sysmac - DB Connection settings) |
| ErrorID | Output | WORD | Connection error ID |

### Function

`DB_Manager` manages the connection state of the DB object.

It uses the connection name configured in Sysmac Studio DB Connection settings.

It centralizes the DB connection handling for all connection requester function blocks.

#### Image - DB connection configuration

`[IMAGE: DB_Manager linked with Sysmac Studio DB Connection settings]`

### Precautions for Correct Use

Use only one `DB_Manager` for the same DB object.

The `Name` input must match the Sysmac Studio DB Connection settings.

***

## DB_Connect_WithMgr

Request a database connection through the DB manager.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    DB_Connect_WithMgr:2
    MyDB:2
    Request:1 Connected:1
    space OtherRequest:1
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|------|--------|-----------|---------|
| MyDB | In/Out | OBJ\DB\BASE | DB object |
| Request | Input | BOOL | Request a connection to DB |
| Connected | Output | BOOL | Connected to DB |
| OtherRequest | Output | BOOL | Another instance need DB connection |

### Function

`DB_Connect_WithMgr` requests access to the database connection managed by `DB_Manager`.

`Connected` indicates that the connection is available.

`OtherRequest` indicates that another instance needs the DB connection.

#### Image - Simple DB request

`[IMAGE: Simple request using DB_Connect_WithMgr, DB query FB, and DB_Close_WithMgr]`

### Precautions for Correct Use

Use this function block with a DB object managed by `DB_Manager`.

***

## DB_Close_WithMgr

Request database disconnection through the DB manager.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    DB_Close_WithMgr:2
    MyDB:2
    Request:1 Disconnected:1
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|------|--------|-----------|---------|
| MyDB | In/Out | OBJ\DB\BASE | DB object |
| Request | Input | BOOL | Request a connection to DB |
| Disconnected | Output | BOOL | Connected to DB |

### Function

`DB_Close_WithMgr` requests the DB manager to close the database connection.

`Disconnected` indicates the disconnection status.

### Precautions for Correct Use

Use this function block after the database request sequence.

# Sample Programming

The sample below shows the intended sequence for a simple database request.

1. Request the connection with `DB_Connect_WithMgr`.
2. Execute the database request.
3. Close the connection with `DB_Close_WithMgr`.

`[IMAGE: Simple DB request sequence]`

# IAG

No IAG.
