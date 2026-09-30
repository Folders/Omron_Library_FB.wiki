# Object description

The `ROBOT` object provides a standardized command interface between an Omron PLC and the **ACE Robot Interface** V+ project.

User-oriented PLC function blocks generate robot commands. The ACE project receives these commands, interprets them, and executes the corresponding V+ routines.

The same ACE project can be used for multiple robots. Robot-specific behavior is defined by the PLC commands and parameters.

| Protocol | Status | Usage |
|---|---|---|
| EtherCAT | Production | Standard production communication |
| Ethernet TCP Socket | Tested | Alternative communication and testing |
| Modbus | Prototype | Robot side requires cleanup; PLC side not implemented |

`Robot_PRIVATE_Core` and `Robot_PRIVATE_Cmd` are internal implementation blocks and must not be used directly in application code.

**EtherCAT communication setup**

Configure the ACE V+ external connection with the PLC communication signals:

![ACE V+ Module configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/robot/ethercat_config_1.png)

Configure the EtherCAT device data size in ACE:

![ACE EtherCAT configuration](./images/robot/ethercat_config_2.png)

Configure the EtherCAT process data mapping in Sysmac Studio:

![Sysmac EtherCAT process data mapping](./images/robot/ethercat_config_3.png)

Map the EtherCAT device variables to the ROBOT configuration FB variables:

![Sysmac EtherCAT variable mapping](./images/robot/ethercat_config_4.png)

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

class Robot_Config_EC
Robot_Config_EC: ⇆ ARRAY EC_ToRobot
Robot_Config_EC: ⇆ ARRAY EC_FromRobot
Robot_Config_EC: ⇥ BOOL Enable

class Robot_Config_TCP
Robot_Config_TCP: ⇥ UINT Port
Robot_Config_TCP: ⇥ STRING Ip
Robot_Config_TCP: ⇥ BOOL Enable

Robot_Config_EC <..> ROBOT
Robot_Config_TCP <..> ROBOT

class RC_Power
class RC_Calibrate
class RC_Attach
class RC_Detach
class RC_SetTool
class RC_SetFrame
class RC_Reset
class RC_Stop
class RC_MoveRelative
class RC_MoveAbsolute
class RC_MoveZ
class RC_Posture
class RC_Speed
class RC_OutABit
class RC_JogMode
class RC_MoveJOG

ROBOT <-- RC_Power
ROBOT <-- RC_Calibrate
ROBOT <-- RC_Attach
ROBOT <-- RC_Detach
ROBOT <-- RC_SetTool
ROBOT <-- RC_SetFrame
ROBOT <-- RC_Reset
ROBOT <-- RC_Stop
ROBOT <-- RC_MoveRelative
ROBOT <-- RC_MoveAbsolute
ROBOT <-- RC_MoveZ
ROBOT <-- RC_Posture
ROBOT <-- RC_Speed
ROBOT <-- RC_OutABit
ROBOT <-- RC_JogMode
ROBOT <-- RC_MoveJOG

namespace Utilities {
    class VectorADD
    class VectorSUB
    class VectorMUL
    class VectorDIV
    class VectorDistance
}

namespace Palette {
    class Robot_Config_Palette
    class RC_GetPalettePose
}

ROBOT <-- Robot_Config_Palette
Robot_Config_Palette <-- RC_GetPalettePose
```

## Precautions for Correct Use

- Use only one communication configuration FB for each ROBOT object.
- EtherCAT is the production communication method.
- TCP communication is tested and uses port `5000` by default.
- Modbus communication is not implemented on the PLC side.
- `Robot_PRIVATE_Core` and `Robot_PRIVATE_Cmd` are internal blocks.

> **Warning**
>
> `PoseTool` and `PoseFrame` currently use component-by-component offsets and do not apply a complete 3D coordinate transformation.
>
> This implementation is suitable for the current SCARA application, where `Yaw` remains `0°` and `Pitch` remains `180°`. If these orientation values change, the robot enters a fault because the corresponding axes are not available.
>
> A complete transformation with rotation matrices must be implemented before using this calculation with robots or applications requiring variable tool or frame orientation.

> **Warning**
>
> `RC_JogMode` is not fully validated.
>
> Entering JOG mode may require the robot task to be detached before switching the controller to JOG mode. The current implementation does not fully manage this sequence and must be considered unfinished.

## Structure

```text
ROBOT
├── Cfg
│       ├── Done (BOOL)                         Configuration is done
│       ├── Error (BOOL)                        Configuration error
│       ├── Tool (sPOSE)                        Tool offset
│       └── Frame (sPOSE)                       Frame offset
├── Cmd
│       ├── ResetRobot (BOOL)                   Reset robot fault
│       ├── ResetFB (BOOL)                      Reset all function blocks
│       ├── PowerOn (BOOL)                      Power ON request
│       ├── Calibrate (BOOL)                    Calibration request
│       ├── Attache (BOOL)                      Attach request
│       ├── Detache (BOOL)                      Detach request
│       └── JOG                                 JOG commands
├── Sta
│       ├── Connected (BOOL)                    Communication established
│       ├── Enabled (BOOL)                      Robot is used
│       ├── Ready (BOOL)                        Robot is ready
│       ├── Powered (BOOL)                      Robot is powered
│       ├── Attached (BOOL)                     Robot is attached
│       ├── JOG (BOOL)                          Robot is in JOG mode
│       ├── CalibrationNeeded (BOOL)            Calibration is required
│       ├── MotionWaiting (BOOL)                Robot is waiting on movement
│       ├── Fault (BOOL)                        Robot fault
│       ├── Commissioning (BOOL)                Commissioning mode
│       ├── Id_Send (UDINT)                     Last command ID sent
│       └── Id_Done (UDINT)                     Last command ID completed
├── RobotSta
│       ├── Id_Primary (UDINT)                  Primary command ID completed
│       ├── Id_Secondary (UDINT)                Auxiliary command ID completed
│       ├── Command (eCmd)                      Last command executed
│       ├── Pose (sPOSE)                        Raw robot pose
│       ├── Robot (eRobot_RobotStatus)          Robot status
│       ├── Motion (eRobot_MotionStatus)        Motion status
│       ├── Mode (eRobot_ModeStatus)            Robot mode
│       ├── ErrorCode (eRobot_Error)            Robot error code
│       ├── Progress (INT)                      Motion progress [%]
│       └── Flags
│               ├── Toggle (BOOL)               Communication toggle
│               ├── Waiting (BOOL)              Primary task waits for motion
│               ├── Busy_Primary (BOOL)         Primary command busy
│               ├── Busy_Auxiliary (BOOL)       Auxiliary command busy
│               ├── InFault (BOOL)              Robot waits for reset
│               ├── Use_TCP (BOOL)              TCP protocol active
│               ├── Use_Modbus (BOOL)           Modbus protocol active
│               └── Use_EtherCAT (BOOL)         EtherCAT protocol active
├── Msg
│       └── Alarms (BOOL)                       Robot alarm
├── Xch
│       ├── Id (UDINT)                          Last generated command ID
│       ├── Id_Ack (UDINT)                      Command acknowledgement
│       ├── Buffer (ARRAY[0..4] OF TO_ROBOT)    Command buffer
│       ├── Size (UINT)                         Buffer size
│       └── Num (UINT)                          Number of buffered commands
├── PoseTool (sPOSE)                            TCP/tool position in World coordinates
└── PoseFrame (sPOSE)                           TCP/tool position relative to configured Frame

sPOSE
├── X (REAL)                                    X position [mm]
├── Y (REAL)                                    Y position [mm]
├── Z (REAL)                                    Z position [mm]
├── Yaw (REAL)                                  Yaw angle [°]
├── Pitch (REAL)                                Pitch angle [°]
└── Roll (REAL)                                 Roll angle [°]

PALETTE
├── Cfg
│       ├── NumberColumns (UINT)                Number of columns
│       ├── NumberRows (UINT)                   Number of rows
│       ├── PalletConfig (ePalletPattern)       Pallet pattern
│       └── TravDirection (BOOL)                Traversal direction
├── Cmd
│       ├── MoveToHome (BOOL)                   Move to Home reference
│       ├── MoveToColumn (BOOL)                 Move to Column reference
│       ├── MoveToRow (BOOL)                    Move to Row reference
│       ├── SaveHome (BOOL)                     Save current pose as Home
│       ├── SaveColumn (BOOL)                   Save current pose as Column
│       └── SaveRow (BOOL)                      Save current pose as Row
├── Sta
│       ├── Ready (BOOL)                        Palette is ready
│       ├── SavedHome (BOOL)                    Home pose saved
│       ├── SavedColumn (BOOL)                  Column pose saved
│       ├── SavedRow (BOOL)                     Row pose saved
│       └── IndexMax (UINT)                     Number of pallet positions
├── Msg
│       └── Alarms (BOOL)                       Palette alarm
├── Pose
│       ├── Home (sPOSE)                        Home reference
│       ├── Column (sPOSE)                      Column reference
│       └── Row (sPOSE)                         Row reference
└── Xch
        ├── StepCol (sPOSE)                     Column step vector
        ├── StepColHalf (sPOSE)                 Half-column step vector
        └── StepRow (sPOSE)                     Row step vector
```

## Enum

`eCmd` defines the command exchanged with the ACE project.

| Value | Description |
|---|---|
| `rcNoCommand` | No command |
| `rcPowerOn` | Power ON |
| `rcPowerOff` | Power OFF |
| `rcCalibrate` | Calibrate robot |
| `rcAttach` | Attach robot |
| `rcDetache` | Detach robot |
| `rcSetIO` | Set robot output |
| `rcGetIO` | Get robot output |
| `rcMoveAbs` | Absolute joint movement |
| `rcMoveAbsLine` | Absolute linear movement |
| `rcMoveRel` | Relative joint movement |
| `rcMoveRelLine` | Relative linear movement |
| `rcMoveZ` | Z-axis movement |
| `rcPosture` | Set robot posture |
| `rcMoveParam` | Set speed, acceleration, and deceleration |
| `rcErrorCode` | Robot error |
| `rcResetError` | Reset robot error |
| `rcFastStop` | Fast stop |
| `rcJogOn` | Enable JOG mode |
| `rcJogOff` | Disable JOG mode |
| `rcJogMove` | Execute JOG movement |
| `rcSetTool` | Set tool transformation |
| `rcSetFrame` | Set frame transformation |

`eRobot_RobotStatus` reports the controller robot state.

| Value | Description |
|---|---|
| `Resetting` | Resetting after robot power was turned off |
| `FatalError` | Fatal error |
| `WaitingPower` | Waiting for robot power |
| `Initalizing` | Robot initialization |
| `ManualControl` | Manual control mode |
| `Calibrating` | Calibration in progress |
| `OnProgramControl` | Program control active |
| `NotCalibrated` | Robot is not calibrated |
| `LightBlinkSlow` | Power button blinking slowly |
| `LighrBlinkFast` | Power button blinking rapidly |

`eRobot_MotionStatus` reports the current motion state.

| Value | Description |
|---|---|
| `NoMotion` | No motion executed |
| `Moving` | Motion in progress |
| `MotionDone` | Motion stopped at planned location |
| `ErrorPosition` | Position error correction |
| `Stop_Belt` | Stopped by belt window |
| `Brake_Stopping` | Brake stop in progress |
| `Brake_Stopped` | Stopped by brake instruction |
| `ES_Stopping` | Emergency stop deceleration |
| `ES_Stopped` | Emergency stop state |
| `Force_Stopping` | Stop-on-force deceleration |
| `Force_Stopped` | Stopped by force condition |
| `Spin_Nullung` | SPIN nulling |
| `Spin_Stopped` | SPIN movement stopped |

`eRobot_ModeStatus` reports the active robot mode.

| Value | Description |
|---|---|
| `Manual` | Manual mode |
| `FreeJoint` | Free-joint mode |
| `IndividualJoint` | Individual joint control |
| `World` | World coordinate control |
| `Tool` | Tool coordinate control |
| `Computer` | Computer control |
| `Unused` | Unused |
| `Jog` | JOG mode |
| `Align` | Align mode |
| `Frame` | Frame mode |

`eRobot_Error` contains the ACE/V+ error codes returned by the robot.

`ePalletPattern` defines the PLC-side pallet pattern.

| Value | Description |
|---|---|
| `Grid` | Square pallet shape |
| `OffsetRight` | Odd rows offset to the right |
| `OffsetLeft` | Odd rows offset to the left |
| `Long` | Odd rows contain one additional position |
| `Short` | Odd rows contain one fewer position |

# Function and Function Blocks (FB)

| Function Block | Description |
|---|---|
| `VectorADD` | Add two poses component by component. |
| `VectorSUB` | Subtract two poses component by component. |
| `VectorMUL` | Multiply a pose by a factor. |
| `VectorDIV` | Divide a pose by a factor. |
| `VectorDistance` | Calculate Cartesian distance between two poses. |
| `Robot_Config_TCP` | Configure robot communication through TCP sockets. |
| `Robot_Config_EC` | Configure robot communication through EtherCAT. |
| `RC_Power` | Control robot high power. |
| `RC_Calibrate` | Calibrate the robot. |
| `RC_Attach` | Attach the robot to the program task. |
| `RC_Detach` | Detach the robot from the program task. |
| `RC_SetTool` | Set the active tool transformation. |
| `RC_SetFrame` | Set the active frame transformation. |
| `RC_Reset` | Reset a robot error. |
| `RC_Stop` | Request a fast robot stop. |
| `RC_MoveRelative` | Move the robot relative to the current position. |
| `RC_MoveAbsolute` | Move the robot to an absolute pose. |
| `RC_MoveZ` | Move only the robot Z axis. |
| `RC_Posture` | Select robot posture for the next joint movement. |
| `RC_Speed` | Set robot speed, acceleration, and deceleration. |
| `RC_OutABit` | Set a robot digital output. |
| `RC_JogMode` | Request robot JOG mode. |
| `RC_MoveJOG` | Execute a JOG movement. |
| `Robot_Config_Palette` | Configure a PLC-side pallet coordinate helper. |
| `RC_GetPalettePose` | Return a pallet pose from an index. |

***

## VectorADD

Adds two `sPOSE` values component by component.

```mermaid
block-beta
    columns 5
    L0["⇥ EN"]:2
    FB["VectorADD"]
    R0["↦ VectorADD"]:2
    L1["⇥ In1"]:2
    space
    R1["↦ Out"]:2
    L2["⇥ In2"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `EN` | Input | `BOOL` |  | Enable function |
| `In1` | Input | `OBJ\ROBOT\sPOSE` |  | Vector 1 |
| `In2` | Input | `OBJ\ROBOT\sPOSE` |  | Vector 2 |
| `Out` | Output | `OBJ\ROBOT\sPOSE` |  | Sum |
| `VectorADD` | Output | `BOOL` |  | Function return |

### Function

Calculates `Out = In1 + In2` for `X`, `Y`, `Z`, `Yaw`, `Pitch`, and `Roll`.

### Precautions for Correct Use

This is a component-by-component calculation. It is not a geometric coordinate transformation.

***

## VectorSUB

Subtracts one `sPOSE` value from another component by component.

```mermaid
block-beta
    columns 5
    L0["⇥ EN"]:2
    FB["VectorSUB"]
    R0["↦ VectorSUB"]:2
    L1["⇥ In1"]:2
    space
    R1["↦ Out"]:2
    L2["⇥ In2"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `EN` | Input | `BOOL` |  | Enable function |
| `In1` | Input | `OBJ\ROBOT\sPOSE` |  | Vector 1 |
| `In2` | Input | `OBJ\ROBOT\sPOSE` |  | Vector 2 |
| `Out` | Output | `OBJ\ROBOT\sPOSE` |  | Difference |
| `VectorSUB` | Output | `BOOL` |  | Function return |

### Function

Calculates `Out = In1 - In2` for `X`, `Y`, `Z`, `Yaw`, `Pitch`, and `Roll`.

### Precautions for Correct Use

This is a component-by-component calculation. It is not a geometric coordinate transformation.

***

## VectorMUL

Multiplies each component of an `sPOSE` value by a REAL factor.

```mermaid
block-beta
    columns 5
    L0["⇥ EN"]:2
    FB["VectorMUL"]
    R0["↦ VectorMUL"]:2
    L1["⇥ In"]:2
    space
    R1["↦ Out"]:2
    L2["⇥ Val"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `EN` | Input | `BOOL` |  | Enable function |
| `In` | Input | `OBJ\ROBOT\sPOSE` |  | Vector |
| `Val` | Input | `REAL` |  | Factor |
| `Out` | Output | `OBJ\ROBOT\sPOSE` |  | Product |
| `VectorMUL` | Output | `BOOL` |  | Function return |

### Function

Multiplies `X`, `Y`, `Z`, `Yaw`, `Pitch`, and `Roll` by `Val`.

### Precautions for Correct Use

The factor is applied to all six pose components.

***

## VectorDIV

Divides each component of an `sPOSE` value by a REAL factor.

```mermaid
block-beta
    columns 5
    L0["⇥ EN"]:2
    FB["VectorDIV"]
    R0["↦ VectorDIV"]:2
    L1["⇥ In1"]:2
    space
    R1["↦ Out"]:2
    L2["⇥ Val"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `EN` | Input | `BOOL` |  | Enable function |
| `In1` | Input | `OBJ\ROBOT\sPOSE` |  | Vector |
| `Val` | Input | `REAL` |  | Divisor |
| `Out` | Output | `OBJ\ROBOT\sPOSE` |  | Result |
| `VectorDIV` | Output | `BOOL` |  | Function return |

### Function

Calculates the inverse of `Val`, then applies it to all six pose components.

### Precautions for Correct Use

`Val` is used directly as the divisor.

***

## VectorDistance

Calculates the Cartesian distance between two `sPOSE` positions.

```mermaid
block-beta
    columns 5
    L0["⇥ EN"]:2
    FB["VectorDistance"]
    R0["↦ VectorDistance"]:2
    L1["⇥ In1"]:2
    space
    R1["↦ Distance"]:2
    L2["⇥ In2"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `EN` | Input | `BOOL` |  | Enable function |
| `In1` | Input | `OBJ\ROBOT\sPOSE` |  | Vector 1 |
| `In2` | Input | `OBJ\ROBOT\sPOSE` |  | Vector 2 |
| `Distance` | Output | `REAL` |  | Difference |
| `VectorDistance` | Output | `BOOL` |  | Function return |

### Function

Calculates `SQRT((ΔX²) + (ΔY²) + (ΔZ²))`. `Yaw`, `Pitch`, and `Roll` are not used.

### Precautions for Correct Use

The returned value is a positional distance only.

***

## Robot_Config_TCP

Configures the ROBOT object for communication with the ACE project through a TCP socket.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["Robot_Config_TCP"]
    R0["↦ ENO"]:2
    L1["⇆ ETH_Cmd"]:2
    space
    space:2
    L2["⇆ ETH_CmdArray"]:2
    space
    space:2
    L3["⇆ ETH_Sta"]:2
    space
    space:2
    L4["⇆ ETH_StaArray"]:2
    space
    space:2
    L5["⇥ Enable"]:2
    space
    space:2
    L6["⇥ Port"]:2
    space
    space:2
    L7["⇥ Ip"]:2
    space
    space:2
    L8["⇥ Commissioning"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `ENO` | Output | `BOOL` |  | Robot is used |
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `ETH_Cmd` | In/Out | `OBJ\ROBOT\COMM\TO_ROBOT` |  | Command to send |
| `ETH_CmdArray` | In/Out | `ARRAY[0..39] OF BYTE` |  | Command array |
| `ETH_Sta` | In/Out | `OBJ\ROBOT\COMM\FROM_ROBOT` |  | Status received |
| `ETH_StaArray` | In/Out | `ARRAY[0..59] OF BYTE` |  | Status array |
| `Enable` | Input | `BOOL` |  | Use the robot |
| `Port` | Input | `UINT` | 5000 | TCP communication port |
| `Ip` | Input | `STRING[16]` |  | Robot IP address |
| `Commissioning` | Input | `BOOL` |  | Put robot in commissioning mode |

### Function

Opens the TCP communication, exchanges the standardized command and status structures, and runs the common robot command core.

### Precautions for Correct Use

The ACE project and PLC must use the same communication protocol and TCP port.

***

## Robot_Config_EC

Configures the ROBOT object for communication with the ACE project through EtherCAT.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["Robot_Config_EC"]
    R0["↦ ENO"]:2
    L1["⇆ EC_ToRobot"]:2
    space
    space:2
    L2["⇆ EC_FromRobot"]:2
    space
    space:2
    L3["⇆ EC_X_Position"]:2
    space
    space:2
    L4["⇆ EC_Y_Position"]:2
    space
    space:2
    L5["⇆ EC_Z_Position"]:2
    space
    space:2
    L6["⇆ EC_Yaw"]:2
    space
    space:2
    L7["⇆ EC_Pitch"]:2
    space
    space:2
    L8["⇆ EC_Roll"]:2
    space
    space:2
    L9["⇆ EC_MotionProgress"]:2
    space
    space:2
    L10["⇥ Enable"]:2
    space
    space:2
    L11["⇥ Commissioning"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `ENO` | Output | `BOOL` |  | Robot is used |
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `EC_ToRobot` | In/Out | `ARRAY[0..255] OF BYTE` |  | Command data to robot |
| `EC_FromRobot` | In/Out | `ARRAY[0..255] OF BYTE` |  | Status data from robot |
| `EC_X_Position` | In/Out | `REAL` |  | Robot X position [mm] |
| `EC_Y_Position` | In/Out | `REAL` |  | Robot Y position [mm] |
| `EC_Z_Position` | In/Out | `REAL` |  | Robot Z position [mm] |
| `EC_Yaw` | In/Out | `REAL` |  | Robot Yaw [°] |
| `EC_Pitch` | In/Out | `REAL` |  | Robot Pitch [°] |
| `EC_Roll` | In/Out | `REAL` |  | Robot Roll [°] |
| `EC_MotionProgress` | In/Out | `REAL` |  | Current movement progress [%] |
| `Enable` | Input | `BOOL` |  | Use the robot |
| `Commissioning` | Input | `BOOL` |  | Put robot in commissioning mode |

### Function

Reads the EtherCAT status data, updates robot pose and motion progress, executes the common command core, and writes commands back to the EtherCAT data area.

### Precautions for Correct Use

Use the EtherCAT mapping defined in the communication setup section.

***

## RC_Power

Requests robot high power and releases it when the request is removed.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_Power"]
    R0["↦ Powered"]:2
    L1["⇥ Request"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ AutoAttach"]:2
    space
    R2["↦ ButtonPressRequest"]:2
    space:2
    space
    R3["↦ Error"]:2
    space:2
    space
    R4["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Request` | Input | `BOOL` |  | Power request of the robot |
| `AutoAttach` | Input | `BOOL` |  | Automatically attach the robot after power |
| `Powered` | Output | `BOOL` |  | Robot is powered |
| `Busy` | Output | `BOOL` |  | Executing |
| `ButtonPressRequest` | Output | `BOOL` |  | External panel button press requested |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Manages the robot high-power request. If the robot safety confirmation timer is enabled, `ButtonPressRequest` indicates that the external panel button must be pressed to confirm servo lock. The robot parameter can be set to `0` to bypass this button confirmation.

### Precautions for Correct Use

`AutoAttach` is used to continue with robot attachment after the power sequence.

***

## RC_Calibrate

Executes the robot calibration command.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_Calibrate"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    space:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Sends the calibration command to the robot.

### Precautions for Correct Use

Calibration is required when the robot reports that calibration is needed.

***

## RC_Attach

Attaches the robot to the task to enable sequence control.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_Attach"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    space:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Sends the attach command to the robot.

### Precautions for Correct Use

The robot must be in a state where attachment is accepted.

***

## RC_Detach

Detaches the robot from the main task.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_Detach"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    space:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Sends the detach command to the robot.

### Precautions for Correct Use

No additional behavior is defined.

***

## RC_SetTool

Applies a tool transformation used to account for a gripper or part offset from the robot tool flange.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_SetTool"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ Location"]:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Location` | Input | `OBJ\ROBOT\sPOSE` |  | Tool reference [sPOSE] |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Sends the tool transformation to the robot. When the command is completed, `Location` is backed up in `MyRobot.Cfg.Tool`.

### Precautions for Correct Use

`PoseTool` feedback does not differ from the raw robot pose until this block has been executed with a non-zero tool offset.

***

## RC_SetFrame

Defines a local coordinate system relative to the robot World coordinate system.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_SetFrame"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ Location"]:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Location` | Input | `OBJ\ROBOT\sPOSE` |  | Frame reference [sPOSE] |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Applies the specified frame transformation to the robot. When the command is completed, `Location` is backed up in `MyRobot.Cfg.Frame`.

### Precautions for Correct Use

`PoseFrame` feedback does not differ from the tool pose until this block has been executed with a non-zero frame offset.

***

## RC_Reset

Requests a reset of the current robot error.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_Reset"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    space:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Sends the robot error reset command.

### Precautions for Correct Use

No additional behavior is defined.

***

## RC_Stop

Requests a fast stop of the current robot movement.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_Stop"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    space:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Sends the fast-stop command to the robot.

### Precautions for Correct Use

No additional behavior is defined.

***

## RC_MoveRelative

Executes a relative robot movement with joint or linear interpolation.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_MoveRelative"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ Location"]:2
    space
    R2["↦ Error"]:2
    L3["⇥ Speed"]:2
    space
    R3["↦ ErrorID"]:2
    L4["⇥ WaitEndMotion"]:2
    space
    space:2
    L5["⇥ LinearMove"]:2
    space
    space:2
    L6["⇥ WorldMove"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Location` | Input | `OBJ\ROBOT\sPOSE` |  | Relative displacement [sPOSE] |
| `Speed` | Input | `REAL` | 0.0 | Speed of movement [%] |
| `WaitEndMotion` | Input | `BOOL` | TRUE | Done when the movement is finished |
| `LinearMove` | Input | `BOOL` | TRUE | Joint movement (=0) or linear movement (=1) |
| `WorldMove` | Input | `BOOL` | FALSE | Move in Frame (=0) or World (=1) coordinates |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Executes a relative movement from the current pose. If `Speed = 0`, the speed change is ignored and the currently configured robot speed is used.

### Precautions for Correct Use

With `WaitEndMotion = FALSE`, `Done` is returned after ACE executes the command without waiting for physical motion completion. A following movement can be triggered from `MyRobot.RobotSta.Progress`. Motion blending must be enabled when movements are chained this way.

***

## RC_MoveAbsolute

Executes an absolute robot movement with joint or linear interpolation.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_MoveAbsolute"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ Location"]:2
    space
    R2["↦ Error"]:2
    L3["⇥ Speed"]:2
    space
    R3["↦ ErrorID"]:2
    L4["⇥ WaitEndMotion"]:2
    space
    space:2
    L5["⇥ LinearMove"]:2
    space
    space:2
    L6["⇥ WorldMove"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Location` | Input | `OBJ\ROBOT\sPOSE` |  | Destination location [sPOSE] |
| `Speed` | Input | `REAL` | 0.0 | Speed of movement [%] |
| `WaitEndMotion` | Input | `BOOL` | TRUE | Done when the movement is finished |
| `LinearMove` | Input | `BOOL` | TRUE | Joint movement (=0) or linear movement (=1) |
| `WorldMove` | Input | `BOOL` | FALSE | Move in Frame (=0) or World (=1) coordinates |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Executes a movement to `Location`. If `Speed = 0`, the speed change is ignored and the currently configured robot speed is used.

### Precautions for Correct Use

With `WaitEndMotion = FALSE`, `Done` is returned after ACE executes the command without waiting for physical motion completion. A following movement can be triggered from `MyRobot.RobotSta.Progress`. Motion blending must be enabled when movements are chained this way.

***

## RC_MoveZ

Executes a movement on the Z axis only.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_MoveZ"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ Zpos"]:2
    space
    R2["↦ Error"]:2
    L3["⇥ Speed"]:2
    space
    R3["↦ ErrorID"]:2
    L4["⇥ WaitEndMotion"]:2
    space
    space:2
    L5["⇥ AbsoluteMove"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Zpos` | Input | `REAL` |  | Destination position |
| `Speed` | Input | `REAL` | 0.0 | Speed of movement [%] |
| `WaitEndMotion` | Input | `BOOL` | TRUE | Done when the movement is finished |
| `AbsoluteMove` | Input | `BOOL` | FALSE | Relative movement (=0) or absolute movement (=1) |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

If `AbsoluteMove = FALSE`, `Zpos` is relative to the current pose. If `Speed = 0`, the speed change is ignored and the currently configured robot speed is used.

### Precautions for Correct Use

`WaitEndMotion` uses the same completion behavior as the other movement commands.

***

## RC_Posture

Changes the robot posture selection between lefty and righty.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_Posture"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ Righty"]:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Righty` | Input | `BOOL` | FALSE | Lefty (=0) or righty (=1) |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Sets the arm posture used for the next joint movement.

### Precautions for Correct Use

The posture setting applies to joint movement behavior.

***

## RC_Speed

Updates robot movement parameters.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_Speed"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ Velocity"]:2
    space
    R2["↦ Error"]:2
    L3["⇥ Acceleration"]:2
    space
    R3["↦ ErrorID"]:2
    L4["⇥ Deceleration"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `Velocity` | Input | `REAL` | 0.0 | Robot speed [%] |
| `Acceleration` | Input | `REAL` | 0.0 | Robot acceleration [%] |
| `Deceleration` | Input | `REAL` | 0.0 | Robot deceleration [%] |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Sends velocity, acceleration, and deceleration parameters to the robot.

### Precautions for Correct Use

No additional behavior is defined.

***

## RC_OutABit

Changes the value of one robot output signal.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_OutABit"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ BitVal"]:2
    space
    R2["↦ Error"]:2
    L3["⇥ Signal"]:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `BitVal` | Input | `BOOL` |  | Value to set |
| `Signal` | Input | `UINT` |  | Output signal [1..16 for XIO, 17..20 for TIO] |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Writes `BitVal` to the selected robot output signal.

### Precautions for Correct Use

Use the signal numbering defined by the robot project.

***

## RC_JogMode

Requests entry to or exit from robot JOG mode.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_JogMode"]
    R0["↦ InJog"]:2
    L1["⇥ Request"]:2
    space
    R1["↦ Busy"]:2
    space:2
    space
    R2["↦ Error"]:2
    space:2
    space
    R3["↦ ErrorID"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Request` | Input | `BOOL` |  | JOG mode request |
| `InJog` | Output | `BOOL` |  | Robot is in JOG mode |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Manages the JOG mode request.

### Precautions for Correct Use

> **Warning**
>
> `RC_JogMode` is not fully validated. Entering JOG mode may require the robot task to be detached before switching the controller to JOG mode. The current implementation does not fully manage this sequence and must be considered unfinished.

***

## RC_MoveJOG

Executes a JOG order in World or Joint mode for a selected axis or joint.

```mermaid
block-beta
    columns 5
    L0["⇆ MyRobot"]:2
    FB["RC_MoveJOG"]
    R0["↦ Done"]:2
    L1["⇥ Execute"]:2
    space
    R1["↦ Busy"]:2
    L2["⇥ InJoint"]:2
    space
    R2["↦ Error"]:2
    L3["⇥ Axis"]:2
    space
    R3["↦ ErrorID"]:2
    L4["⇥ Speed"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Execute` | Input | `BOOL` |  | Execute |
| `InJoint` | Input | `BOOL` | TRUE | World (=0) or Joint (=1) JOG |
| `Axis` | Input | `USINT` |  | Axis or joint to move [1..6] |
| `Speed` | Input | `REAL` | 0.0 | Speed of movement [%] |
| `Done` | Output | `BOOL` |  | Done |
| `Busy` | Output | `BOOL` |  | Executing |
| `Error` | Output | `BOOL` |  | Error |
| `ErrorID` | Output | `OBJ\ROBOT\COMM\eRobot_Error` |  | Error code |

### Function

Executes the requested JOG movement on the selected axis or joint.

### Precautions for Correct Use

Use together with `RC_JogMode`. JOG mode management is not fully validated.

***

## Robot_Config_Palette

Creates and manages a pallet object from three robot reference poses. The pallet is calculated entirely on the PLC side.

```mermaid
block-beta
    columns 5
    L0["⇆ MyPalette"]:2
    FB["Robot_Config_Palette"]
    R0["↦ ENO"]:2
    L1["⇆ MyRobot"]:2
    space
    space:2
    L2["⇥ Enable"]:2
    space
    space:2
    L3["⇥ NumberColumns"]:2
    space
    space:2
    L4["⇥ NumberRows"]:2
    space
    space:2
    L5["⇥ PalletConfig"]:2
    space
    space:2
    L6["⇥ TravDirection"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `ENO` | Output | `BOOL` |  | Robot is used |
| `MyPalette` | In/Out | `OBJ\ROBOT\PALETTE\BASE` |  | Palette object |
| `MyRobot` | In/Out | `OBJ\ROBOT\BASE` |  | Robot object |
| `Enable` | Input | `BOOL` |  | Enable palette object |
| `NumberColumns` | Input | `UINT` | 0 | Number of columns |
| `NumberRows` | Input | `UINT` | 0 | Number of rows |
| `PalletConfig` | Input | `OBJ\ROBOT\PALETTE\ePalletPattern` | Grid | Pallet pattern |
| `TravDirection` | Input | `BOOL` | FALSE | First-row return (=0) or serpentine (=1) |

### Function

Uses Home, Column, and Row reference poses to calculate PLC-side pallet position vectors.

### Precautions for Correct Use

This helper does not configure an ACE robot frame. The calculated pallet coordinates remain on the PLC side.

***

## RC_GetPalettePose

Returns the calculated pose associated with a pallet index.

```mermaid
block-beta
    columns 5
    L0["⇆ MyPalette"]:2
    FB["RC_GetPalettePose"]
    R0["↦ Done"]:2
    L1["⇥ GetPose"]:2
    space
    R1["↦ Error"]:2
    L2["⇥ Index"]:2
    space
    R2["↦ Location"]:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| `MyPalette` | In/Out | `OBJ\ROBOT\PALETTE\BASE` |  | Palette object |
| `GetPose` | Input | `BOOL` |  | Get pose request |
| `Index` | Input | `UINT` | 0 | Selected pallet position [1..IndexMax] |
| `Done` | Output | `BOOL` |  | Done |
| `Error` | Output | `BOOL` |  | Wrong parameter |
| `Location` | Output | `OBJ\ROBOT\sPOSE` |  | Location of the selected index |

### Function

Converts the selected pallet index into a pose using the pallet configuration and calculated step vectors.

### Precautions for Correct Use

`Index` must reference a valid pallet position.

# Sample Programming

Typical robot sequence:

1. Configure the ROBOT object with `Robot_Config_EC` or `Robot_Config_TCP`.
2. Request high power with `RC_Power`.
3. Execute `RC_Calibrate` when `MyRobot.Sta.CalibrationNeeded` is active.
4. Attach the robot with `RC_Attach` or use the `AutoAttach` option of `RC_Power`.
5. Apply the tool and frame with `RC_SetTool` and `RC_SetFrame` when required.
6. Execute movement commands.

For motion chaining, set `WaitEndMotion = FALSE` and use `MyRobot.RobotSta.Progress` to determine when the next order can be issued. Motion blending must be enabled for overlapping movements.

# IAG

No ROBOT-specific IAG component is currently documented.
