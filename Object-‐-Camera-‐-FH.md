# Object description

The `FH` object interfaces an Omron FH vision controller with an NJ/NX PLC over EtherCAT. It handles trigger requests and controller commands through `OBJ\CAMERA\FH\BASE`.

`FH_PRIVATE_Cmd` is an internal command block. Do not instantiate it directly.

## Block diagram

```mermaid
%%{init: {'theme':'neutral', 'class': {'hideEmptyMembersBox':'true'}}}%%
classDiagram
class FH_Config
FH_Config: ⇥ BOOL Enabled
FH_Config: ⇥ EC_TriggerReady(BOOL)
FH_Config: ↦ EC_Trigger(BOOL)
FH_Config: ⇆ MyFH(OBJ\CAMERA\FH\BASE)
class FH_TriggerRequest
FH_TriggerRequest: ⇥ BOOL Request
class FH_GetUnitData
FH_GetUnitData: ⇥ DINT Unit
FH_GetUnitData: ⇥ DINT External_Ref
class FH_SetUnitData
FH_SetUnitData: ⇥ REAL Data
class FH_SetUnitData_Follow
FH_SetUnitData_Follow: ⇥ REAL Data
class FH_SwitchScene
FH_SwitchScene: ⇥ SINT Scene
class FH_SwitchSceneGroup
FH_SwitchSceneGroup: ⇥ SINT SceneGroup
class FH_SetLayout
FH_SetLayout: ⇥ SINT Layout
class FH_Save
class FH_Restart
class FH_Macro
FH_Macro: ⇥ USINT Macro
class FH_Macro_Follow
FH_Macro_Follow: ⇥ USINT Macro
FH_Config <..> FH
FH <-- FH_TriggerRequest
FH <-- FH_GetUnitData
FH <-- FH_SetUnitData
FH <-- FH_SetUnitData_Follow
FH <-- FH_SwitchScene
FH <-- FH_SwitchSceneGroup
FH <-- FH_SetLayout
FH <-- FH_Save
FH <-- FH_Restart
FH <-- FH_Macro
FH <-- FH_Macro_Follow
```

## Precautions for Correct Use

Connect `FH_Config` to the FH EtherCAT command and trigger signals. Use the same `MyFH` object in the configuration and command blocks.

## Structure

`OBJ\CAMERA\FH\BASE`:

```text
FH
├── Cmd
│   └── Trigger (BOOL) — Trigger order
├── Sta
│   ├── Enabled (BOOL) — Is used
│   ├── Ready (BOOL) — Is ready to work
│   ├── Done (BOOL) — Trigger done
│   ├── Fault (BOOL) — Is in fault
│   └── Commissioning (BOOL) — Is in commissioning mode
└── Xch
    ├── Cmd
    │   ├── Code (DWORD) — Code of command - Check EtherCAT command
    │   ├── Parameter_0 (DINT) — Parameter 0 of command
    │   ├── Parameter_1 (DINT) — Parameter 1 of command
    │   ├── Parameter_2 (DINT) — Parameter 2 of command
    │   ├── Parameter_3 (DINT) — Parameter 3 of command
    │   ├── Order (BOOL) — Order given by a function
    │   ├── Done (BOOL) — Handshake of done given by a function
    │   └── Id_Currant (SINT) — Id from currant request
    ├── Sta
    │   ├── Ready (BOOL) — FH ready to receive an ordre
    │   ├── Execute (BOOL) — Command in execution
    │   ├── Request (BOOL) — Command in requested
    │   ├── Done (BOOL) — Command is done
    │   ├── Fault (BOOL) — Command in fault
    │   ├── Code_Echo (DWORD) — Feedback of command code
    │   ├── Code (DWORD) — Response code
    │   ├── Data (DINT) — Response datas
    │   └── Error (DWORD) — Error code
    └── Id_Max (SINT) — Number of command FB
```

## Enum

No enumeration is declared for `OBJ\CAMERA\FH`.

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| `FH_Config` | Map EtherCAT command and trigger signals to the FH object. |
| `FH_TriggerRequest` | Request an FH trigger and report the completed result. |
| `FH_GetUnitData` | Read an external reference value from a flow unit. |
| `FH_SetUnitData` | Write an external reference value to a flow unit. |
| `FH_SetUnitData_Follow` | Write an external reference value when it changes. |
| `FH_SwitchScene` | Select the active scene. |
| `FH_SwitchSceneGroup` | Select the active scene group. |
| `FH_SetLayout` | Select the active layout. |
| `FH_Save` | Save the FH project. |
| `FH_Restart` | Restart the FH controller. |
| `FH_Macro` | Send a value through an FH macro. |
| `FH_Macro_Follow` | Send a value through an FH macro when it changes. |

***

## FH_Config

Map EtherCAT command and trigger signals to the FH object.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Enabled:1 ENO:1
    EC_CommandCompletion:1 EC_CommandRequest:1
    EC_CommandReady:1 EC_CommandCode:1
    EC_CommandCodeEcho:1 EC_CommandParameter0:1
    EC_ResponseCode:1 EC_CommandParameter1:1
    EC_ResponseData:1 EC_CommandParameter2:1
    EC_ErrorCode:1 EC_CommandParameter3:1
    EC_TriggerReady:1 EC_Trigger:1
    EC_Busy:1 space
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| ENO | Output | BOOL |  | Config is enabled |
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Enabled | Input | BOOL |  | Use the FH |
| EC_CommandCompletion | Input | BOOL |  | Completed command execution |
| EC_CommandReady | Input | BOOL |  | Ready for command execution |
| EC_CommandCodeEcho | Input | DWORD |  | Echo back of command code |
| EC_ResponseCode | Input | DWORD |  | Response code |
| EC_ResponseData | Input | DINT |  | Return value of command |
| EC_ErrorCode | Input | DWORD |  | Specific code for each error |
| EC_CommandRequest | Output | BOOL |  | Request command execution |
| EC_CommandCode | Output | DWORD |  | Code for each command |
| EC_CommandParameter0 | Output | DINT |  | Parameter 0 of command |
| EC_CommandParameter1 | Output | DINT |  | Parameter 1 of command |
| EC_CommandParameter2 | Output | DINT |  | Parameter 2 of command |
| EC_CommandParameter3 | Output | DINT |  | Parameter 3 of command |
| EC_TriggerReady | Input | BOOL |  | Trigger is ready |
| EC_Busy | Input | BOOL |  | Image processing |
| EC_Trigger | Output | BOOL |  | Trigger command |

### Function

Map EtherCAT command feedback and requests, including command parameters, response data, and trigger signals. Update `MyFH.Sta` and the command exchange structure.

### Precautions for Correct Use

Connect the FH EtherCAT command and trigger signals to the corresponding `EC_` variables.

***

## FH_TriggerRequest

Request an FH trigger and report the completed result.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Request:1 ENO:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| ENO | Output | BOOL |  | Result ready |
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  | FH object |
| Request | Input | BOOL |  | Trigger request |

### Function

Set `MyFH.Cmd.Trigger` from `Request`. `ENO` reports the completed trigger result and remains set until the request is released.

### Precautions for Correct Use

Use the same `MyFH` instance configured by `FH_Config`.

***

## FH_GetUnitData

Read an external reference value from a flow unit.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    Unit:1 Data:1
    External_Ref:1 Busy:1
    space Error:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| Unit | Input | DINT |  | Function number in the flow |
| External_Ref | Input | DINT |  | Data number in the external reference tables |
| Done | Output | BOOL |  | Done |
| Data | Output | REAL |  | Received value |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Read the value identified by `Unit` and `External_Ref`. Return the received value through `Data`.

### Precautions for Correct Use

Use the FH external reference table to select `Unit` and `External_Ref`.

***

## FH_SetUnitData

Write an external reference value to a flow unit.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    Data:1 Busy:1
    Unit:1 Error:1
    External_Ref:1 space
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| Data | Input | REAL |  | Value to write |
| Unit | Input | DINT |  | Function number in the flow |
| External_Ref | Input | DINT |  | Data number in the external reference tables |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Write `Data` to the reference identified by `Unit` and `External_Ref`. The command converts the REAL value to DINT with a factor of 1000.

### Precautions for Correct Use

Use the FH external reference table to select `Unit` and `External_Ref`.

***

## FH_SetUnitData_Follow

Write an external reference value when it changes.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    Data:1 Busy:1
    Unit:1 Error:1
    External_Ref:1 space
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| Data | Input | REAL |  | Value to write on change |
| Unit | Input | DINT |  | Function number in the flow |
| External_Ref | Input | DINT |  | Data number in the external reference tables |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Read the selected reference and send a write command when `Data` changes. The write command converts the REAL value to DINT with a factor of 1000.

### Precautions for Correct Use

Use the FH external reference table to select `Unit` and `External_Ref`.

***

## FH_SwitchScene

Select the active scene.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    Scene:1 Busy:1
    space Error:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| Scene | Input | SINT |  | Scene to set |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Send the scene selection command with `Scene`.

### Precautions for Correct Use

Use the same `MyFH` instance configured by `FH_Config`.

***

## FH_SwitchSceneGroup

Select the active scene group.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    SceneGroup:1 Busy:1
    space Error:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| SceneGroup | Input | SINT |  | Scene Group to switch |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Send the scene group selection command with `SceneGroup`.

### Precautions for Correct Use

Use the same `MyFH` instance configured by `FH_Config`.

***

## FH_SetLayout

Select the active layout.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    Layout:1 Busy:1
    space Error:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| Layout | Input | SINT |  | Layout to switch [0..8] |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Send the layout selection command with `Layout`.

### Precautions for Correct Use

`Layout` is documented in the FB interface as `[0..8]`.

***

## FH_Save

Save the FH project.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    space Busy:1
    space Error:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Send the command to save the FH project.

### Precautions for Correct Use

Use the same `MyFH` instance configured by `FH_Config`.

***

## FH_Restart

Restart the FH controller.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    space Busy:1
    space Error:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Send the command to restart the FH controller.

### Precautions for Correct Use

Use the same `MyFH` instance configured by `FH_Config`.

***

## FH_Macro

Send a value through an FH macro.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Execute:1 Done:1
    Macro:1 Busy:1
    Data:1 Error:1
    Ratio:1 space
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Execute | Input | BOOL |  | Execute |
| Macro | Input | USINT |  | Macro id to execute |
| Data | Input | REAL |  | Data to send |
| Ratio | Input | REAL | 1.0 | Ratio of data |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

Execute the macro selected by `Macro`. Convert `Data × Ratio × 1000` to the command parameter.

### Precautions for Correct Use

The FH macro can read the command value with `ARGUMENTVALUE#(0)/1000`.

***

## FH_Macro_Follow

Send a value through an FH macro when it changes.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFH:2
    Enabled:1 Done:1
    Macro:1 Busy:1
    Data:1 Error:1
    Ratio:1 space
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyFH | In/Out | OBJ\CAMERA\FH\BASE |  |  |
| Enabled | Input | BOOL |  | Order to set data |
| Macro | Input | USINT |  | Macro id to execute |
| Data | Input | REAL |  | Data to send |
| Ratio | Input | REAL | 1.0 | Ratio of data |
| Done | Output | BOOL |  | Done |
| Busy | Output | BOOL |  | Executing |
| Error | Output | BOOL |  | Error |

### Function

While `Enabled`, send the macro command when `Data` or `Ratio` changes. Convert `Data × Ratio × 1000` to the command parameter.

### Precautions for Correct Use

The FH macro can read the command value with `ARGUMENTVALUE#(0)/1000`.

# Sample Programming

Call `FH_Config` with the FH EtherCAT signals. Pass the same `MyFH` instance to `FH_TriggerRequest` and the required command FBs.

# IAG

No IAG graphic is included with the FH object on `Prototype`.
