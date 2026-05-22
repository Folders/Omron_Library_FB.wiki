# Object description

Load cell object used to manage force measurement, calibration commands, and measurement status.

The object stores measured values, calibration information, status information, and command requests.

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

class Loadcell_Config_Omron

Loadcell_Config_Omron: ⇥ BOOL Enable
Loadcell_Config_Omron: ⇥ REAL Max_Force
Loadcell_Config_Omron: ⇥ BOOL Commissioning

Loadcell_Config_Omron: ⇆ EC_DetectSta(WORD)
Loadcell_Config_Omron: ⇆ EC_ExecuteSta(WORD)
Loadcell_Config_Omron: ⇆ EC_MeasurementValue(REAL)
Loadcell_Config_Omron: ⇆ EC_CalibResponseSID(UINT)
Loadcell_Config_Omron: ⇆ EC_CalibCommandSID(UINT)
Loadcell_Config_Omron: ⇆ EC_CalibCommand(WORD)
Loadcell_Config_Omron: ⇆ EC_CalibData(REAL)

LOADCELL <-- Loadcell_Config_Omron
```

## Precautions for Correct Use

The object stores measurement values and calibration information.

Configuration depends on the function block implementation.

## Structure

```text
LOADCELL
├── Cfg
│    └── MaxForce (REAL)                   Maximum measurable force [u]
├── Cmd
│    ├── CalibZero (BOOL)                  Order to make the zero reference
│    ├── CalibSpan (BOOL)                  Order to make the span reference
│    ├── SetForceRef (BOOL)                Order to set force reference
│    └── ForceSP (REAL)                    Force reference value [u]
├── Sta
│    ├── Enabled (BOOL)                    Object is enabled
│    ├── Running (BOOL)                    Object provides measurements
│    ├── Busy (BOOL)                       Calibration or command in progress
│    ├── Stable (BOOL)                     Measured force is stable
│    ├── Disconnected (BOOL)               Sensor is disconnected
│    └── Commissioning (BOOL)              Is in commissioning mode
├── Msg
│    ├── SensorDisconnected (BOOL)         Sensor communication lost
│    ├── UnderRange (BOOL)                 Measured value below range
│    ├── OverRange (BOOL)                  Measured value above range
│    └── CalibrationError (BOOL)           Calibration failed
├── Xch
│    ├── LastCalibration (DATE_AND_TIME)   Date and time of the last calibration
│    ├── NbCalibration (UINT)              Number of calibrations done
│    └── ForceRef (REAL)                   Reference weight for span [u]
├── Force (REAL)                           Measured force [u]
└── Rate (REAL)                            Relative force to MaxForce [%]
```

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| Loadcell_Config_Omron | Configure NX-RS1201 load cell interface |

***

## Loadcell_Config_Omron

Configure EtherCAT communication and calibration exchange with NX-RS1201.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
columns 2

MyForce space
Enable Execute

Max_Force Measure

Commissioning space

EC_DetectSta EC_ExecuteSta
EC_MeasurementValue EC_CalibResponseSID
EC_CalibCommandSID EC_CalibCommand
EC_CalibData space
```

### Variables

| Name | In/Out | Data Type | Comment |
|------|------|------|------|
| MyForce | In/Out | OBJ\LOADCELL\BASE | Load cell object |
| EC_DetectSta | In/Out | WORD | Detection status |
| EC_ExecuteSta | In/Out | WORD | Executing status |
| EC_MeasurementValue | In/Out | REAL | Force measurement value [u] |
| EC_CalibResponseSID | In/Out | UINT | Calibration command response SID |
| EC_CalibCommandSID | In/Out | UINT | Calibration command SID |
| EC_CalibCommand | In/Out | WORD | Calibration command |
| EC_CalibData | In/Out | REAL | Calibration data |
| Enable | Input | BOOL | Use this load cell |
| Max_Force | Input | REAL | Maximum force of load cell [u] |
| Commissioning | Input | BOOL | Put sensor in commissioning |
| Execute | Output | BOOL | Load cell is used |
| Measure | Output | REAL | Measured force [u] |

### Function

Configure EtherCAT exchange variables.

Update the LOADCELL object values.

Manage calibration commands and responses.

Expose measured force directly to the application.

The NX-RS1201 PDO configuration must be modified.

On the basic I/O map, only two values are required:

- Detect status
- Execute status

To receive REAL measurement values and allow external calibration commands, additional PDO must be added.

Outputs:

- Calibration Command
- Calibration Data
- Calibration Command SID

Inputs:

- Gross Weight REAL
- Calibration Command Response SID

Unused PDO can be removed.

Inputs:

- Gross Weight DINT

> [!TIP]
> Use the FB output directly when writing machine values.
>
> Example:
>
> `Machine.S.TensionTape := Measure`
>
> This avoids intermediate MOVE instructions.

### Precautions for Correct Use

The EtherCAT PDO configuration must match the NX-RS1201 configuration.

# Sample Programming

```iecst
Loadcell_Config_Omron(
    MyForce := MyLoadcell,
    EC_DetectSta := EC_DetectSta,
    EC_ExecuteSta := EC_ExecuteSta,
    EC_MeasurementValue := EC_MeasurementValue,
    EC_CalibResponseSID := EC_CalibResponseSID,
    EC_CalibCommandSID := EC_CalibCommandSID,
    EC_CalibCommand := EC_CalibCommand,
    EC_CalibData := EC_CalibData,
    Enable := TRUE,
    Max_Force := 1000.0,
    Commissioning := FALSE
);

Machine.S.TensionTape := Measure;
```

# IAG

No IAG available.