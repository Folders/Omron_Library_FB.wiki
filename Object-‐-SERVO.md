# Object description

The **SERVO** object manages servolock, commissioning commands, and axis error information.

- `Servo_1S`: Omron 1S servo drive.
- `Servo_JS`: Jenny Science servo drive.
- Object namespace: `OBJ\SERVO`.
- Global object type: `OBJ\SERVO\BASE`.

Automatic operation uses the `Power` input. The object motion commands are processed in commissioning mode.

Source: [Omron_Library_FB — Dev_CaA](https://github.com/Folders/Omron_Library_FB/tree/cb157b813990de252c8388f4e729271ec6a7b87b). Commit `cb157b8`.

## Block diagram

```mermaid
classDiagram
    Servo_1S <..> SERVO
    Servo_JS <..> SERVO
    SERVO <-- MC_InitEncoder_1S
    SERVO <-- MC_Reference_JS
    Servo_1S: ⇆ MyAxis(_sAXIS_REF)
    Servo_1S: ⇥ Error_Code(WORD)
    Servo_1S: ⇥ S_STO(BOOL)
    Servo_1S: ⇥ BOOL Power
    Servo_1S: ⇥ BOOL Enable
    Servo_1S: ⇥ BOOL Active
    Servo_1S: ⇥ BOOL Commissioning
    Servo_1S: ⇥ BOOL Brake_Used
    Servo_1S: ↦ BOOL Powered
    Servo_JS: ⇆ MyAxis(_sAXIS_REF)
    Servo_JS: ⇥ EncoderPos(DINT)
    Servo_JS: ⇥ S_STO(BOOL)
    Servo_JS: ⇥ BOOL Power
    Servo_JS: ⇥ BOOL Enable
    Servo_JS: ⇥ BOOL Active
    Servo_JS: ⇥ BOOL Commissioning
    Servo_JS: ↦ BOOL Powered
```

## Precautions for Correct Use

- Bind `MyAxis` to the configured motion-control axis.
- Use the drive-specific function block.
- `Cmd` motion commands are processed in commissioning mode.
- Position, velocity, and acceleration configuration inputs are copied to `Cfg` for the IAG.

## Dependencies

| FB | Dependency | Description |
|----|------------|-------------|
| Servo_1S | Sysmac motion-control instructions | Power, reset, homing, jog, movement, and stop |
| Servo_1S | MC_InitEncoder_1S | Initialize the Omron 1S encoder |
| Servo_1S | EC_CoESDOWrite | Configure and command brake release |
| Servo_1S | _EC_PDActive, _EC_MBXSlavTbl | EtherCAT availability for brake initialization |
| Servo_JS | Sysmac motion-control instructions | Power, reset, jog, movement, and stop |
| Servo_JS | MC_Reference_JS | Reference the Jenny Science encoder |

## Structure

```text
SERVO
├── Cfg
│   ├── Brake_Used (BOOL)               Brake is used
│   ├── CustomHoming_Used (BOOL)        Custom homing sequence is used
│   ├── IsOmron (BOOL)                  Is Omron servo
│   ├── IsJennyScience (BOOL)           Is Jenny science servo
│   ├── Max_Velocity (LREAL)            °/s Or mm/s
│   ├── Max_Acceleration (LREAL)        °/s² or mm/s²
│   ├── Max_Pos (LREAL)                 Maximum position on IAG [°] or [mm]
│   └── Min_Pos (LREAL)                 Minimum position on IAG [°] or [mm]
├── Cmd
│   ├── Jog_Forward (BOOL)              Jog forward order
│   ├── Jog_Backward (BOOL)             Jog backward order
│   ├── ServoLock (BOOL)                Servolock order
│   ├── Break_Release (BOOL)            Release brake order
│   ├── InitEncoder (BOOL)              Init encoder order
│   ├── Move_Absolute (BOOL)            Move abs order
│   ├── Move_Relative (BOOL)            Move rel order
│   ├── Move_Velocity (BOOL)            Move vel order
│   ├── Home (BOOL)                     Homing order
│   ├── Stop (BOOL)                     Stop order
│   ├── Reset (BOOL)                    Order to reset the drive
│   ├── Vel (LREAL)                     Velocity setpoint [u/s]
│   ├── Jog_Vel (LREAL)                 JOG velocity setpoint [u/s]
│   ├── Acc (LREAL)                     Acceleration setpoint [u/s²]
│   ├── Dec (LREAL)                     Deceleration setpoint [u/s²]
│   └── Pos (LREAL)                     Position/distance setpoint [u]
├── Sta
│   ├── Enabled (BOOL)                  Is enabled
│   ├── Busy_Overall (BOOL)             Is busy
│   ├── Commissioning (BOOL)            In commissioning status
│   └── Braking (BOOL)                  Is braking
├── Msg
│   ├── Error (BOOL)                    Drive is in error
│   ├── Drive_Code (WORD)               Drive error code
│   └── MC_Code (WORD)                  Motion controle error code
└── Xch
    └── Dummy (BOOL)                    Dummy bit
```

`Xch` contains the private exchange structure. `Cfg.CustomHoming_Used` selects an externally managed homing sequence.

## Enum

`Abs_Direction` uses the Sysmac type `_eMC_DIRECTION`.

The branch sample uses `_eMC_DIRECTION#_mcPositiveDirection`. Internally, velocity movement selects `_mcPositiveDirection` or `_mcNegativeDirection` from the sign of `Cmd.Vel`.

No object-specific enumeration is declared in `OBJ\SERVO`.

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| Servo_1S | Manage an Omron 1S servo axis |
| Servo_JS | Manage a Jenny Science servo axis |

***

## Servo_1S

Manage servolock, commissioning commands, and error information for a Omron 1S axis.

```mermaid
block-beta
    columns 5
    IO0L["⇆ MyAxis"]:2
    FB["Servo_1S"]:1
    IO0R["MyAxis ⇆"]:2
    IO1L["⇆ MyServo"]:2
    space
    IO1R["MyServo ⇆"]:2
    I0["Error_Code"]:2
    space
    O0["Powered"]:2
    I1["Power"]:2
    space
    O1["Enabled"]:2
    I2["Active"]:2
    space
    space:2
    I3["Enable"]:2
    space
    space:2
    I4["S_STO"]:2
    space
    space:2
    I5["Abs_Direction"]:2
    space
    space:2
    I6["Brake_Used"]:2
    space
    space:2
    I7["Position_Max"]:2
    space
    space:2
    I8["Position_Min"]:2
    space
    space:2
    I9["Velocity_Max"]:2
    space
    space:2
    I10["Acceleration_Max"]:2
    space
    space:2
    I11["Commissioning"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|------|--------|-----------|--------------|---------|
| MyAxis | In/Out | `_sAXIS_REF` |  |  |
| MyServo | In/Out | `OBJ\SERVO\BASE` |  |  |
| Error_Code | Input | `WORD` |  | Put error code from I/O map |
| Powered | Output | `BOOL` |  | Drive is servolocked |
| Power | Input | `BOOL` |  | Put drive in servolock |
| Active | Input | `BOOL` |  |  |
| Enable | Input | `BOOL` |  |  |
| Enabled | Output | `BOOL` |  |  |
| S_STO | Input | `BOOL` |  | Safety signal is ready |
| Abs_Direction | Input | `_eMC_DIRECTION` |  |  |
| Brake_Used | Input | `BOOL` |  |  |
| Position_Max | Input | `LREAL` | 1 | Maximum postion for IAG [u] |
| Position_Min | Input | `LREAL` | 1 | Minimum postion for IAG [u] |
| Velocity_Max | Input | `LREAL` | 1 | Maximum speed for IAG [u/s] |
| Acceleration_Max | Input | `LREAL` | 100 | Maximum acceleration for IAG [u/s²] |
| Commissioning | Input | `BOOL` |  |  |

The ladder interface uses `Power` as the primary input and `Powered` as the primary output. No `ENO` terminal is declared.

### Function

- Copy `Position_Min`, `Position_Max`, `Velocity_Max`, and `Acceleration_Max` to the corresponding `Cfg` fields.
- Request servolock through `Power` during automatic operation or `Cmd.ServoLock` during commissioning.
- Apply `S_STO` to the normal servolock request.
- Execute jog, absolute movement, relative movement, velocity movement, and stop commands during commissioning.
- Use `Cmd.Pos` as the absolute position or relative distance.
- Use `ABS(Cmd.Vel)` for absolute and relative movement speed. For velocity movement, use its sign to select direction.
- Execute axis reset through `Cmd.Reset`. On reset completion, clear reset, movement, stop, and home commands.
- Set `Cfg.IsOmron` during first-run initialization.
- Initialize the encoder through `Cmd.InitEncoder` and `MC_InitEncoder_1S`.
- Execute `MC_Home` for `Cmd.Home` when `Cfg.CustomHoming_Used` is false.
- Configure brake release through EtherCAT SDO writes when a brake is used. Process `Cmd.Break_Release` while the drive is not servolocked.
- Copy `Error_Code` to `Msg.Drive_Code` and the axis fault code to `Msg.MC_Code`. Set `Msg.Error` when either code is nonzero.
- Set `Sta.Busy_Overall` from encoder initialization, jog, absolute, relative, or velocity movement busy signals while `Enable` and the internal run condition are active.
- Set `Powered` from `MC_Power.Status` outside commissioning mode.
- Clear the commissioning servolock and movement commands when commissioning ends.
- Set `Sta.Enabled` from `Enable`. The `Enabled` output also remains true for the falling-edge processing cycle of `Enable`.

### Precautions for Correct Use

- Map the drive error code to `Error_Code`.
- Set `Brake_Used` according to the drive configuration.
- The block stores `Commissioning` in `Sta.Commissioning` at the end of the commissioning section.
***

## Servo_JS

Manage servolock, commissioning commands, and error information for a Jenny Science axis.

```mermaid
block-beta
    columns 5
    IO0L["⇆ MyAxis"]:2
    FB["Servo_JS"]:1
    IO0R["MyAxis ⇆"]:2
    IO1L["⇆ MyServo"]:2
    space
    IO1R["MyServo ⇆"]:2
    I0["EncoderPos"]:2
    space
    O0["Powered"]:2
    I1["Power"]:2
    space
    O1["Enabled"]:2
    I2["Active"]:2
    space
    space:2
    I3["Enable"]:2
    space
    space:2
    I4["S_STO"]:2
    space
    space:2
    I5["Abs_Direction"]:2
    space
    space:2
    I6["Position_Max"]:2
    space
    space:2
    I7["Position_Min"]:2
    space
    space:2
    I8["Velocity_Max"]:2
    space
    space:2
    I9["Acceleration_Max"]:2
    space
    space:2
    I10["Commissioning"]:2
    space
    space:2
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|------|--------|-----------|--------------|---------|
| MyAxis | In/Out | `_sAXIS_REF` |  |  |
| MyServo | In/Out | `OBJ\SERVO\BASE` |  |  |
| EncoderPos | Input | `DINT` |  | Encoder position from I/O map (Param 6064) |
| Powered | Output | `BOOL` |  | Drive is servolocked |
| Power | Input | `BOOL` |  | Put drive in servolock |
| Active | Input | `BOOL` |  |  |
| Enable | Input | `BOOL` |  |  |
| Enabled | Output | `BOOL` |  |  |
| S_STO | Input | `BOOL` |  | Safety signal is ready |
| Abs_Direction | Input | `_eMC_DIRECTION` |  |  |
| Position_Max | Input | `LREAL` | 1 | Maximum postion for IAG [u] |
| Position_Min | Input | `LREAL` | 1 | Minimum postion for IAG [u] |
| Velocity_Max | Input | `LREAL` | 1 | Maximum speed for IAG [u/s] |
| Acceleration_Max | Input | `LREAL` | 100 | Maximum acceleration for IAG [u/s²] |
| Commissioning | Input | `BOOL` |  |  |

The ladder interface uses `Power` as the primary input and `Powered` as the primary output. No `ENO` terminal is declared.

### Function

- Copy `Position_Min`, `Position_Max`, `Velocity_Max`, and `Acceleration_Max` to the corresponding `Cfg` fields.
- Request servolock through `Power` during automatic operation or `Cmd.ServoLock` during commissioning.
- Apply `S_STO` to the normal servolock request.
- Execute jog, absolute movement, relative movement, velocity movement, and stop commands during commissioning.
- Use `Cmd.Pos` as the absolute position or relative distance.
- Use `ABS(Cmd.Vel)` for absolute and relative movement speed. For velocity movement, use its sign to select direction.
- Execute axis reset through `Cmd.Reset`. On reset completion, clear reset, movement, stop, and home commands.
- Set `Cfg.IsJennyScience` during first-run initialization.
- Reference the axis through `MC_Reference_JS`, using `EncoderPos`.
- Request referencing when the drive is powered and the axis is not homed.
- Copy the axis fault code to `Msg.MC_Code`. Set `Msg.Error` when this code is nonzero. `Msg.Drive_Code` is not updated by this block.
- Set `Sta.Busy_Overall` from jog, absolute, relative, velocity movement, or referencing busy signals while `Enable` and the internal run condition are active.
- Set `Powered` outside commissioning mode when `MC_Power.Status` is true, the axis is homed, and no referencing request is pending.
- Clear the commissioning servolock and movement commands when commissioning ends.
- Set `Sta.Enabled` from `Enable`. The `Enabled` output also remains true for the falling-edge processing cycle of `Enable`.

### Precautions for Correct Use

- Map the encoder actual position, parameter `6064`, to `EncoderPos`.
- Encoder initialization and brake release commands are not implemented by this block.

# Sample Programming

The branch contains the `Servo` sample program with these bindings:

| Instance | FB | MyAxis | MyServo |
|----------|----|--------|---------|
| Servo_Test_Drive1S | Servo_1S | Test_Drive1S | Servo_Drive1S |
| Servo_Test_DriveJS | Servo_JS | Test_DriveJS | Servo_DriveJS |

Both servo objects are global variables of type `OBJ\SERVO\BASE`.

The sample connects the global `Commissioning` flag and uses `_mcPositiveDirection` for `Abs_Direction`. It sets position limits to `0` and `1000`, and velocity and acceleration values to `500`. These are sample values, not function-block defaults.

The sample leaves `Error_Code` and `EncoderPos` unassigned. Bind these inputs to the corresponding drive data for the application.

# IAG

The project imports `Servo_1s_NJ` from `Omron_IAG`.

The servo configuration provides position, velocity, and acceleration values for the IAG. Commissioning commands use the shared `Cmd` structure.

No IAG preview image is included in the supplied documentation assets.
