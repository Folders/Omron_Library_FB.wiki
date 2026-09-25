# Object description

The `INVERTER` object controls analog or EtherCAT drives. It converts a user velocity reference to a motor command and then to the raw drive command. It stores configuration, commands, status, messages, exchange values, velocity feedback, and torque feedback in `OBJ\INVERTER\BASE`.

`Inverter_PRIVATE` is an internal inheritance block. Do not instantiate it directly.

## Block diagram

```mermaid
%%{
    init: {
        'theme':'neutral',
        'class': {'hideEmptyMembersBox': 'true'}
    }
}%%
classDiagram
class Inverter_Config_Analogic
Inverter_Config_Analogic: ⇥ REAL VelocityRef
Inverter_Config_Analogic: ⇥ REAL TensionRef
Inverter_Config_Analogic: ⇥ AD_SpeedFeedback(INT)
Inverter_Config_Analogic: ↦ DA_SpeedSetpoint(INT)
class Inverter_Config_EtherCAT
Inverter_Config_EtherCAT: ⇥ REAL VelocityRef
Inverter_Config_EtherCAT: ⇥ REAL FrequencyRef
Inverter_Config_EtherCAT: ⇆ EC_Command(WORD)
Inverter_Config_EtherCAT: ⇆ EC_Status(WORD)
class Inverter_MoveVelocity
Inverter_MoveVelocity: ⇥ REAL Velocity
Inverter_MoveVelocity: ⇥ BOOL Execute
class Inverter_Reset
Inverter_Reset: ⇥ BOOL ResetDrive
Inverter_Config_Analogic <..> INVERTER
Inverter_Config_EtherCAT <..> INVERTER
INVERTER <-- Inverter_MoveVelocity
INVERTER <-- Inverter_Reset
```

## Precautions for Correct Use

Set the velocity and motor reference pair for the selected drive interface. `VelocityMax = 0` disables the user velocity limit. The analog speed feedback input and the EtherCAT real-frequency input have an initial value of `-9999`.

## Dependencies

| FB | Dependency | Description |
|----|------------|-------------|
| Inverter_Config_Analogic | MovingAverageReset | Speed averaging |
| Inverter_Config_EtherCAT | MovingAverageReset | Speed averaging |

## Structure

```text
INVERTER
├── Cfg
│   ├── Done (BOOL) — Configuration is done
│   ├── Corr (OBJ\INVERTER\LinearScaling) — Linear scaling correction
│   │   ├── SP_a (REAL) — A value of setpoint
│   │   ├── SP_b (REAL) — B value of setpoint
│   │   ├── FB_a (REAL) — A value of feedback
│   │   └── FB_b (REAL) — B value of feedback
│   ├── Factor (REAL) — Factor of convertion [Hz/x]
│   ├── Unit (STRING[6]) — Unit of user command [x]
│   ├── Max_Velocity (REAL) — Value max of setpoint velocity for limit [x]
│   ├── Max_MotorCmd (REAL) — Value max of command motor for limit [Hz or 4000]
│   ├── IsAnalog (BOOL) — Analog drive is used
│   ├── IsEtherCAT (BOOL) — EtherCAT drive is used
│   ├── UsePower (BOOL) — Power function is used
│   ├── UseFeedback (BOOL) — Feedback is used
│   ├── UseReset (BOOL) — Reset function is used
│   ├── UseSpeed (BOOL) — Speed command function is used
│   └── UseOverspeed (BOOL) — Overspeed is used
├── Sta
│   ├── Powered (BOOL) — Drive is powered
│   ├── Ready (BOOL) — Drive is ready to run
│   ├── Run (BOOL) — Drive is running
│   ├── CW (BOOL) — Rotation of motor in clockwise
│   ├── CCW (BOOL) — Rotation of motor in counter clockwise
│   ├── InVelocity (BOOL) — Motor is in velocity
│   ├── Stopped (BOOL) — Motor is stopped
│   ├── Warning (BOOL) — Drive in warning
│   ├── Fault (BOOL) — Drive in fault
│   ├── Commissioning (BOOL) — Motor is in commissioning mode
│   └── Enabled (BOOL) — Inverter is on machine (for option)
├── Cmd
│   ├── Vel (REAL) — Velocity command [x]
│   ├── Trq (REAL) — Torque command [%]
│   ├── Overspeed (REAL) — Overspeed setpoint
│   ├── RunVel (BOOL) — Order to run - Velocity
│   ├── RunTrq (BOOL) — Order to run - Torque
│   ├── Power (BOOL) — Power the drive
│   ├── Reset (BOOL) — Reset the drive
│   ├── CW (BOOL) — run in normal direction
│   └── CCW (BOOL) — run in other direction
├── Msg
│   ├── DriveFault (BOOL) — Error or trip occurred for the unit or Inverter
│   ├── Remote (BOOL) — Operations from EtherCAT are disabled
│   ├── Optional_Board (BOOL) — Error on optional board EtherCAT
│   ├── Reset_NotWork (BOOL) — Reset don't work
│   ├── Warning_Drive (BOOL) — Warning occurred for the unit or Inverter
│   ├── Cmd_Limited (BOOL) — Motor command is limited
│   ├── VelocityTooHigh (BOOL) — Input velocity is higher of max
│   ├── Feedback_TooHigh (BOOL) — Output velocity is higher of max
│   └── TooMuchConfig (BOOL) — Too much configuration bloc
├── Xch
│   ├── Motor_SP (REAL) — Command motor value [Hz]
│   └── Motor_FB (REAL) — Feedback motor value [Hz]
├── Vel (REAL) — Velocity feedback [x]
└── Trq (REAL) — Torque feedback [x]
```

## Enum

No INVERTER enumeration is declared in the object data types.

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| `Inverter_Config_Analogic` | Configure an analog inverter, its analog speed signals, and digital direction, reset, and fault signals. |
| `Inverter_Config_EtherCAT` | Configure an EtherCAT inverter using command, status, frequency, torque, and fault data. |
| `Inverter_MoveVelocity` | Set a target velocity and direction for an inverter. |
| `Inverter_Reset` | Request a drive reset and report the fault status. |

***

## Inverter_Config_Analogic

Configure an analog inverter, its analog speed signals, and digital direction, reset, and fault signals.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyInverter:2
    Enable:1 ENO:1
    AD_SpeedFeedback:1 DA_SpeedSetpoint:1
    ID_DriveFault:1 OD_CW:1
    VelocityRef:1 OD_CCW:1
    TensionRef:1 OD_Reset:1
    VelocityUnit:1 space
    VelocityMax:1 space
    TensionMax:1 space
    FactorAD:1 space
    Feedback_Used:1 space
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| ENO | Output | BOOL |  |  |
| MyInverter | In/Out | OBJ\INVERTER\BASE |  | Inverter |
| Enable | Input | BOOL |  | Enabled the invertor |
| AD_SpeedFeedback | Input | INT | -9999 | Analog motor speed feedback [0..4000] |
| DA_SpeedSetpoint | Output | INT |  | Analog motor speed command [0..4000] |
| ID_DriveFault | Input | BOOL |  | Drive in fault |
| VelocityRef | Input | REAL | 100 | User velocity reference corresponding to TensionRef [UserUnit] |
| TensionRef | Input | REAL | 10 | Motor command reference corresponding to VelocityRef [V] |
| VelocityUnit | Input | STRING[6] |  | User velocity unit [rpm, m/min, pcs/min] |
| VelocityMax | Input | REAL | 0 | Maximum user velocity [UserUnit] (Disabled = 0) |
| TensionMax | Input | REAL | 10 | Volt maximum of motor [V] |
| FactorAD | Input | REAL | 400 | Conversion factor from motor command to raw drive command [4000/10V] |
| Feedback_Used | Input | BOOL |  | Speed feedback is used |
| Commissioning | Input | BOOL | False | Put inverter in commissioning |
| OD_CW | Output | BOOL |  | CW order |
| OD_CCW | Output | BOOL |  | CCW order |
| OD_Reset | Output | BOOL |  | Reset drive order |

### Function

The block applies the common inverter configuration and command processing. It computes the in-velocity status from averaged speed feedback.

### Precautions for Correct Use

For a 0–4000 analog output covering 0–10 V, set `FactorAD` to `400`. Set `Feedback_Used` when analog speed feedback is available.

***

## Inverter_Config_EtherCAT

Configure an EtherCAT inverter using command, status, frequency, torque, and fault data.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyInverter:2
    EC_Command:2
    EC_Frequency_Reference:2
    EC_Output_Frequency:2
    EC_Status:2
    EC_RealFrequency:1 ENO:1
    EC_FaultMonitor:1 FaultCode:1
    EC_Torque:1 Fault_Status:1
    Enable:1 space
    VelocityRef:1 space
    FrequencyRef:1 space
    VelocityUnit:1 space
    VelocityMax:1 space
    FrequencyMax:1 space
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| ENO | Output | BOOL |  |  |
| MyInverter | In/Out | OBJ\INVERTER\BASE |  | Inverter |
| EC_Command | In/Out | WORD |  | ECAT: Command word for inverter |
| EC_Frequency_Reference | In/Out | UINT |  | ECAT: Frequency setpoint [0.01 Hz] |
| EC_Output_Frequency | In/Out | UINT |  | ECAT: Frequency feedback (Drive cmd) [0.01 Hz] |
| EC_Status | In/Out | WORD |  | ECAT: Status bits from inverter |
| EC_RealFrequency | Input | DINT | -9999 | ECAT: Frequency feedback (Real feedback with encorder) [0.01 Hz] |
| EC_FaultMonitor | Input | UINT |  | ECAT: Last error of inverter |
| EC_Torque | Input | INT |  | ECAT: Torque of the inverter |
| Enable | Input | BOOL |  | Enabled the inverter |
| FaultCode | Output | WORD |  | Code of fault |
| VelocityRef | Input | REAL | 100 | User velocity reference corresponding to FrequencyRef [UserUnit] |
| FrequencyRef | Input | REAL | 50 | Motor command reference corresponding to VelocityRef [Hz] |
| VelocityUnit | Input | STRING[6] |  | User velocity unit [rpm, m/min, pcs/min] |
| VelocityMax | Input | REAL | 0 | Maximum user velocity [UserUnit] (Disabled = 0) |
| FrequencyMax | Input | REAL | 50 | Frequency maximum of motor [Hz] (Empty = 50Hz) |
| Fault_Status | Output | BOOL |  | Drive or FB in fault (=1) |
| Commissioning | Input | BOOL | False | Put inverter in commissioning |

### Function

The block handles EtherCAT command and status words and uses the available frequency feedback to compute the in-velocity status.

### Precautions for Correct Use

The frequency references use `[0.01 Hz]`; for example, `50 Hz` corresponds to the raw value `5000`. `EC_RealFrequency = -9999` indicates that this input is not used.

***

## Inverter_MoveVelocity

Set a target velocity and direction for an inverter.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyAxis:2
    Execute:1 InVelocity:1
    Velocity:1 space
    Reverse:1 space
    Overspeed_Used:1 space
    Overspeed:1 space
    Overspeed_LimitMin:1 space
    Overspeed_LimitMax:1 space
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| MyAxis | In/Out | OBJ\INVERTER\BASE |  | Inverter |
| Execute | Input | BOOL |  | Execute co |
| InVelocity | Output | BOOL |  | Velocity is reached |
| Velocity | Input | REAL |  | Target velocity [unit] |
| Reverse | Input | BOOL | False | Revers direction |
| Overspeed_Used | Input | BOOL | False | Overspeed is used |
| Overspeed | Input | REAL | 0 | Overspeed for invertor [%] (Empty = 0) |
| Overspeed_LimitMin | Input | REAL | -5 | Limit min of overspeed [%] |
| Overspeed_LimitMax | Input | REAL | 5 | Limit max of overspeed [%] |

### Function

When the inverter is ready, `Execute` issues the velocity command. `Reverse` selects the direction. Optional overspeed parameters adjust the velocity command; `InVelocity` reports the status.

### Precautions for Correct Use

`Overspeed_Used` selects the optional overspeed calculation.

***

## Inverter_Reset

Request a drive reset and report the fault status.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    Axis:2
    ResetDrive:1 ENO:1
    space Fault_Status:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|---|---|---|---|---|
| ENO | Output | BOOL |  |  |
| Axis | In/Out | OBJ\INVERTER\BASE |  |  |
| ResetDrive | Input | BOOL |  |  |
| Fault_Status | Output | BOOL |  | Drive or FB in fault (=1) |

### Function

The block sets `Axis.Cmd.Reset` on a reset request. Its internal logic retries a reset up to three times when the inverter is in fault.

### Precautions for Correct Use

The block reports a failed reset through `Axis.Msg.Reset_NotWork`.

# Sample Programming

Analog configuration: `VelocityRef = 100`, `TensionRef = 10`, and `FactorAD = 400` correspond to `100 [VelocityUnit] = 10 V = 4000` raw analog units. For EtherCAT, `VelocityRef = 100` and `FrequencyRef = 50` define `100 [VelocityUnit] = 50 Hz = 5000` raw frequency units.

# IAG

An INVERTER IAG graphic is not specified in the `Prototype` object files.
