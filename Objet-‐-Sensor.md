# Object description

SENSOR manages digital and analog sensors with common status, commissioning, teaching, filtering, transition detection, and analog scaling functions.

Digital sensors can be configured as simple sensors, transition sensors, or digital-to-analog sensors.

Analog sensors use the same structure. Only the configuration FB changes.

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

class Sensor_Simple
Sensor_Simple: ⇥ BOOL Enabled
Sensor_Simple: ⇥ BOOL Use_Debounce
Sensor_Simple: ⇥ TIME DebounceTime
Sensor_Simple: ⇥ BOOL Use_LivingTime
Sensor_Simple: ⇥ TIME LivingTime
Sensor_Simple: ⇆ IO_Input(BOOL)
Sensor_Simple: ⇆ MySensor(OBJ\SENSOR\BASE)

class Sensor_TriState
Sensor_TriState: ⇥ BOOL Enabled
Sensor_TriState: ⇥ TIME TimeDetection
Sensor_TriState: ⇆ IO_Input(BOOL)
Sensor_TriState: ⇆ MySensor(OBJ\SENSOR\BASE)

class Sensor_ToAnalog
Sensor_ToAnalog: ⇥ BOOL Run
Sensor_ToAnalog: ⇥ BOOL Enabled
Sensor_ToAnalog: ⇥ TIME Pulse
Sensor_ToAnalog: ⇥ REAL Level_On
Sensor_ToAnalog: ⇥ REAL Level_Off
Sensor_ToAnalog: ↦ AnalogOut(REAL)
Sensor_ToAnalog: ⇆ IO_Input(BOOL)
Sensor_ToAnalog: ⇆ MySensor(OBJ\SENSOR\BASE)

class Sensor_Analog
Sensor_Analog: ⇥ BOOL Enabled
Sensor_Analog: ⇥ REAL Input_Min
Sensor_Analog: ⇥ REAL Input_Max
Sensor_Analog: ⇥ REAL Output_Min
Sensor_Analog: ⇥ REAL Output_Max
Sensor_Analog: ⇥ REAL Offset
Sensor_Analog: ⇥ STRING[6] Unit
Sensor_Analog: ⇥ REAL Average
Sensor_Analog: ⇥ BOOL Use_Teaching
Sensor_Analog: ⇥ BOOL Use_Limit
Sensor_Analog: ⇆ IO_Integer(INT)
Sensor_Analog: ⇆ MySensor(OBJ\SENSOR\BASE)

class Sensor_Analog_IOLink
Sensor_Analog_IOLink: ⇥ BOOL Enabled
Sensor_Analog_IOLink: ⇆ IO_Data(ARRAY[0..1] OF BYTE)
Sensor_Analog_IOLink: ⇆ MySensor(OBJ\SENSOR\BASE)

class Sensor_WithBuzzer
Sensor_WithBuzzer: ⇥ BOOL Enabled
Sensor_WithBuzzer: ⇆ MySensor(OBJ\SENSOR\BASE)
Sensor_WithBuzzer: ⇆ MyBuzzer(OBJ\BUZZER\BASE)

Sensor_Simple <..> SENSOR
Sensor_TriState <..> SENSOR
Sensor_ToAnalog <..> SENSOR
Sensor_Analog <..> SENSOR
Sensor_Analog_IOLink <..> SENSOR
Sensor_WithBuzzer <..> SENSOR
Sensor_WithBuzzer <..> BUZZER
```

## Precautions for Correct Use

Use one sensor configuration FB per SENSOR object instance.

## Dependencies

| FB | Dependency | Description |
|----|------------|-------------|
| Sensor_WithBuzzer | BUZZER | Required for commissioning audio feedback |

## Structure

```text
SENSOR
├── Cfg
│       ├── Simple (BOOL)            Simple sensor, with living time and debounce
│       ├── DtoA (BOOL)              Convert numerical sensor in "analog" value
│       ├── TriState (BOOL)          With time input, give Transition state, detection and no detection
│       ├── Filtered (BOOL)          Filtered with ON and OFF timers
│       ├── IsDigital (BOOL)         Is a digital sensor
│       ├── IsAnalog (BOOL)          Is an analog sensor
│       ├── AnalogTeached (BOOL)     Analog sensor with teaching
│       └── WithSound (BOOL)         Sound output is used
├── Cmd
│       ├── Teach (BOOL)             Teaching command of sensor
│       └── Buzzer_Order (BOOL)      Detection is signaled with buzzer
├── Sta
│       ├── Used (BOOL)              Is used on the machines
│       ├── InTeaching (BOOL)        Teaching is running
│       ├── Commissioning (BOOL)     Sensor in commissioning mode
│       ├── Buzzer_Ready (BOOL)      Sensor can use buzzer
│       ├── Input_Di (BOOL)          Sensor value without treatment
│       └── Input_An (REAL)          Sensor value without treatment
├── Xch
│       ├── Max (REAL)               Maximum input value
│       ├── Min (REAL)               Minumum input value
│       ├── Normalized (REAL)        Analog output in 0-100 [%]
│       └── Unit (STRING[6])         Unit of output [u]
├── Detection (BOOL)                 The sensor detects
├── NoDetection (BOOL)               The sensor detects nothing
├── Transition (BOOL)                Transition of state (Up and Down)
└── Analog (REAL)
```

## Enum

No enum.

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| Sensor_Simple | Basic digital sensor with debounce and living time |
| Sensor_TriState | Digital sensor with transition, detection and no detection states |
| Sensor_ToAnalog | Convert a digital signal into an analog value |
| Sensor_Analog | Scale a standard analog input |
| Sensor_Analog_IOLink | Scale an IO-Link analog input |
| Sensor_WithBuzzer | Link sensor state to buzzer during commissioning |

***

## Sensor_Simple

Basic digital sensor with debounce and living time.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MySensor:2
    IO_Input:2
    Enabled:1 ENO:1
    Use_Debounce:1 space
    DebounceTime:1 space
    Use_LivingTime:1 space
    LivingTime:1 space
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|---|---|---|---|
| ENO | Output | BOOL | Enabled |
| MySensor | In/Out | OBJ\SENSOR\BASE |  |
| IO_Input | In/Out | BOOL | Sensor input |
| Enable | Input | BOOL | Use the sensor |
| Use_Debounce | Input | BOOL | Waiting time to activate the output |
| DebounceTime | Input | TIME | Time for debounce [s] |
| Use_LivingTime | Input | BOOL | Leaves the output active for a while |
| LivingTime | Input | TIME | Time for livingtime [s] |
| Commissioning | Input | BOOL | Put sensor in commissioning |

### Function

This FB provides two options:

- `Debounce`: the input must remain ON during the configured time before `MySensor.Detection` rises.
- `LivingTime`: the output remains ON after the input falls.

Debounce can filter input noise or delay alarm activation.

Living time can keep an alarm active for a minimum amount of time.

### Precautions for Correct Use

No specific precaution.

***

## Sensor_TriState

Digital sensor with transition, detection and no detection states.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MySensor:2
    IO_Input:2
    Enabled:1 ENO:1
    TimeDetection:1 space
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|---|---|---|---|
| ENO | Output | BOOL | Enabled |
| MySensor | In/Out | OBJ\SENSOR\BASE |  |
| IO_Input | In/Out | BOOL | Sensor input |
| Enable | Input | BOOL | Use the sensor |
| TimeDetection | Input | TIME | Time of detection for define state [s] |
| Commissioning | Input | BOOL | Put sensor in commissioning |

### Function

TriState mode is intended for blinking sensors detecting moving products.

Three states are available:

- `Transition`: normal behavior. Products are moving and signal transitions are detected.
- `NoDetection`: no product detected during the configured time.
- `Detection`: sensor remains continuously active without transitions during the configured time, indicating a blocked product.

### Precautions for Correct Use

No specific precaution.

***

## Sensor_ToAnalog

Convert a pulsed digital signal into an analog value.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MySensor:2
    IO_Input:2
    Run:1 ENO:1
    Enabled:1 AnalogOut:1
    Pulse:1 space
    Level_On:1 space
    Level_Off:1 space
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|---|---|---|---|
| ENO | Output | BOOL | Enabled |
| MySensor | In/Out | OBJ\SENSOR\BASE |  |
| IO_Input | In/Out | BOOL | Sensor input |
| Run | Input | BOOL | Process to convert in analog |
| Enable | Input | BOOL | Use the sensor |
| Pulse | Input | TIME | Time of a cycle to compute analog value [s] |
| AnalogOut | Output | REAL | Analog value of sensor [%] |
| Level_On | Input | REAL | Analog level for "Detection" digital value [%] |
| Level_Off | Input | REAL | Analog level for "No detection" digital value [%] |
| Commissioning | Input | BOOL | Put sensor in commissioning |

### Function

During the configured `Pulse` period, the FB measures how long the input remains ON and computes a percentage value.

Examples:

- Input ON during 100% of `Pulse`: analog value = 100%
- Input ON during 50% of `Pulse`: analog value = 50%

The computed value is available in `MySensor.Analog` and `AnalogOut`.

Defining `Level_On` and `Level_Off` enables the digital output with hysteresis behavior: SET when the analog value rises above `Level_On`, RESET when it falls below `Level_Off`.

### Precautions for Correct Use

No specific precaution.

***

## Sensor_Analog

Scale a standard analog input.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MySensor:2
    IO_Integer:2
    Enabled:1 ENO:1
    Input_Min:1 Output:1
    Input_Max:1 space
    Output_Min:1 space
    Output_Max:1 space
    Offset:1 space
    Unit:1 space
    Average:1 space
    Use_Teaching:1 space
    Use_Limit:1 space
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|---|---|---|---|
| ENO | Output | BOOL | Sensor is used on machine |
| MySensor | In/Out | OBJ\SENSOR\BASE |  |
| IO_Integer | In/Out | INT | Analog sensor input (from integer) |
| Enable | Input | BOOL | Use the sensor |
| Input_Min | Input | REAL | Minimum input value (init) [analog] |
| Input_Max | Input | REAL | Maximum input value (init) [analog] |
| Output_Min | Input | REAL | Output value at minimum input value [u] |
| Output_Max | Input | REAL | Output value at maximum input value [u] |
| Offset | Input | REAL | Offset added to output value [u] |
| Unit | Input | STRING[6] | User unity of output |
| Average | Input | REAL | Number of value to average |
| Use_Teaching | Input | BOOL | The sensor can be teached |
| Use_Limit | Input | BOOL | The output is limited with the min and max value |
| Commissioning | Input | BOOL | Put sensor in commissioning |
| Output | Output | REAL | Output value |

### Function

Analog sensors use the same structure. Only the configuration FB changes.

`Sensor_Analog` is used for standard analog inputs with `INT` input data.

The FB directly scales the input value using `Input_Min`, `Input_Max`, `Output_Min`, and `Output_Max`.

The output value can be adjusted using `Offset`.

The `Unit` parameter is used to display information on the IAG.

If needed, the FB can average the signal. Define the moving average size with `Average`.

`Use_Teaching` allows the operator, during commissioning, to update `Input_Min` and `Input_Max` from the HMI using a teaching function.

By default, scaling is not limited to `Output_Min` and `Output_Max`, but the output can be constrained by enabling `Use_Limit`.

### Precautions for Correct Use

No specific precaution.

***

## Sensor_Analog_IOLink

Scale an IO-Link analog input.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MySensor:2
    IO_Data:2
    Enabled:1 ENO:1
    Input_Min:1 Output:1
    Input_Max:1 space
    Output_Min:1 space
    Output_Max:1 space
    Offset:1 space
    Unit:1 space
    Average:1 space
    Use_Teaching:1 space
    Use_Limit:1 space
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|---|---|---|---|
| ENO | Output | BOOL | Sensor is used on machine |
| MySensor | In/Out | OBJ\SENSOR\BASE |  |
| IO_Data | In/Out | ARRAY[0..1] OF BYTE | Analog input from IO-Link sensor |
| Enable | Input | BOOL | Use the sensor |
| Input_Min | Input | REAL | Minimum input value (init) [analog] |
| Input_Max | Input | REAL | Maximum input value (init) [analog] |
| Output_Min | Input | REAL | Output value at minimum input value [u] |
| Output_Max | Input | REAL | Output value at maximum input value [u] |
| Offset | Input | REAL | Offset added to output value [u] |
| Unit | Input | STRING[6] | User unity of output |
| Average | Input | REAL | Number of value to average |
| Use_Teaching | Input | BOOL | The sensor can be teached |
| Use_Limit | Input | BOOL | The output is limited with the min and max value |
| Commissioning | Input | BOOL | Put sensor in commissioning |
| Output | Output | REAL | Output value |

### Function

`Sensor_Analog_IOLink` has the same behavior as `Sensor_Analog`.

Only the analog input source changes. The input value is received from an IO-Link sensor with `ARRAY[0..1] OF BYTE`.

### Precautions for Correct Use

No specific precaution.

***

## Sensor_WithBuzzer

Link a sensor to a buzzer during commissioning.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MySensor:2
    MyBuzzer:2
    Enabled:1 ENO:1
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|---|---|---|---|
| ENO | Output | BOOL | Enabled |
| MySensor | In/Out | OBJ\SENSOR\BASE |  |
| MyBuzzer | In/Out | OBJ\BUZZER\BASE |  |
| Enable | Input | BOOL | Link a sensor to a buzzer |

### Function

This FB allows the line buzzer to provide audio feedback for sensor commissioning.

From the IAG, select the sensor to monitor. All other sensors are temporarily ignored.

When the selected sensor is ON, the buzzer is activated.

### Precautions for Correct Use

No specific precaution.

# Sample Programming

Instantiate one `OBJ\SENSOR\BASE` variable for each sensor.

Use one configuration FB according to the sensor type.

# IAG

The IAG displays sensor state, analog values, commissioning information, and teaching functions.

`Sensor_WithBuzzer` can be used to provide audio feedback during commissioning.
