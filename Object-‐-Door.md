# Description of Object

The `DOOR` object provides a generic management layer for machine doors, guards, and access protections.

The object supports several configurations:

* Simple monitored door
* PLC-controlled movable door
* Safety interlocked door
* Multi-door zone systems

The object separates:

* Configuration parameters (`Cfg`)
* User commands (`Cmd`)
* Runtime status (`Sta`)
* Internal interlock exchanges (`Xch`)

The root states provide a generic interface independent of the hardware configuration:

* `IsOpen`
* `IsClosed`

When interlock mode is enabled, `IsClosed` only becomes `TRUE` when the door is physically closed and safely locked.

The object also includes a software interlock layer used to:

* Prevent unsafe actions
* Coordinate multiple doors inside a zone
* Block opening or locking depending on machine conditions
* Manage commissioning behavior

The `DOOR` object can therefore be used as a common abstraction layer for all machine access systems.

> [!WARNING]
> The PLC-controlled movable door is not done for the moment.

## Structure
General structure
``` 
DOOR
├── Cfg
│       ├── AsInterlock (BOOL)       Door uses a locking system
│       ├── IsMovable (BOOL)         Door can be opened and closed by PLC
│       └── InZone (BOOL)            Door belongs to a multi-door safety zone
├── Cmd
│       ├── Open (BOOL)              Request to open the door
│       ├── Close (BOOL)             Request to close the door
│       ├── Lock (BOOL)              Request to lock the door
│       └── Unlock (BOOL)            Request to unlock the door
├── Sta
│       ├── Used (BOOL)              Door is enabled in the machine
│       ├── Ready (BOOL)             Door control is ready to work
│       ├── Closed (BOOL)            Door is physically closed
│       ├── Locked (BOOL)            Door is closed and locked
│       ├── Openable (BOOL)          Door can currently be opened
│       ├── Closable (BOOL)          Door can currently be closed
│       ├── Lockable (BOOL)          Door can currently be locked
│       ├── Unlockable (BOOL)        Door can currently be unlocked
│       ├── Commissioning (BOOL)     Door is in commissioning mode
│       └── InterlockError (BOOL)    Interlock safety condition failed
├── Xch
│       ├── Open (BOOL)              Internal interlock open request
│       ├── Close (BOOL)             Internal interlock close request
│       ├── Lock (BOOL)              Internal interlock lock request
│       └── Unlock (BOOL)            Internal interlock unlock request
├── IsOpen (BOOL)                    Generic door open status
└── IsClosed (BOOL)                  Generic safe closed status
```
# Function and Function Blocks (FB)

## Door_Config_General

### Description

`Door_Config_General` configures a generic monitored door.

This block is intended for doors without PLC-controlled movement.  
The door state is determined from external signals and safety feedbacks.

This configuration can be used for:

- Safety doors
- Access panels
- Mechanically operated doors
- External safety interlocks

Other configuration blocks may exist for specific hardware or automatically movable doors.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyDoor:2
    Activate:1 ENO:1
    io_Closed:1 io_Interlock:1
    io_Locked:1 space
    AsInterlock:1 space
    PowerToLock:1 space
    Enabled:1 space
    Commissioning:1 space
end
```

### Variables
| Name | In/Out | Data Type | Initial Value | Comment |
|---|---|---|---|---|
| ENO | Output | BOOL | FALSE | Door is working |
| MyDoor | In/Out | OBJ\DOOR | - | Door object |
| Activate | Input | BOOL | FALSE | Activate the door |
| io_Closed | Input | BOOL | FALSE | Door is closed |
| io_Locked | Input | BOOL | FALSE | Door is closed and locked from safety system |
| AsInterlock | Input | BOOL | FALSE | Door uses an interlock system |
| PowerToLock | Input | BOOL | FALSE | Locking logic type (`FALSE` = power to unlock, `TRUE` = power to lock) |
| Enabled | Input | BOOL | TRUE | Door is mounted in the machine |
| Commissioning | Input | BOOL | FALSE | Put door in commissioning mode |
| io_Interlock | Output | BOOL | FALSE | Lock or unlock command |

### Functioning

The block updates the `DOOR` object according to external door signals.

`io_Closed` represents the physical closed position of the door.

When `AsInterlock` is enabled:

- `io_Locked` is used to validate the safe locked condition
- `MyDoor.IsClosed` only becomes `TRUE` when the door is closed and locked

The block also controls the interlock output through `io_Interlock`.

The output behavior depends on `PowerToLock`:

- `FALSE`: output energizes to unlock
- `TRUE`: output energizes to lock

When commissioning mode is enabled, interlock restrictions may be bypassed for maintenance operations.

### Precautions for Correct Use

- `io_Locked` should come from a safety-rated locking device
- `io_Closed` and `io_Locked` must remain logically consistent
- Incorrect `PowerToLock` configuration may invert locking behavior
- Commissioning mode must only be used during maintenance or setup
- If `Enabled` is `FALSE`, the door is ignored by the system