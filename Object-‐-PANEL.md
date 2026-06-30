# Object description

This object represents physical operator devices such as push buttons, selector switches, key switches, and indicator lamps.

The object provides a separation between the physical hardware and the machine function.

For example, the application code can use a function-oriented object name such as `Panel_Start`, while the configuration manages the physical inputs and outputs. Different configurations can therefore be used depending on machine options, line layout, or electrical installation.

The object also allows virtual controls on the HMI. HMI buttons use the same PANEL object and automatically follow the configured state and lamp color.

Selector switches are frequently wired or mounted incorrectly. Displaying the real switch position on the HMI helps identify installation or wiring errors.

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

class Panel_ButtonLight
class Panel_ButtonLight_Slave
class Panel_ButtonLight_ES
class Panel_ButtonLight_Set
class Panel_Switch_2Pos
class Panel_Switch_3Pos

Panel_ButtonLight <..> PANEL
Panel_ButtonLight_Slave <..> PANEL
Panel_ButtonLight_ES <..> PANEL
Panel_ButtonLight_Set <..> PANEL
Panel_Switch_2Pos <..> PANEL
Panel_Switch_3Pos <..> PANEL
```

## Precautions for Correct Use

- Only one primary configuration shall be used for a PANEL object.
- Slave configurations can be used to associate additional physical devices with the same function.
- Safety devices cannot be commanded from the HMI.

## Structure

```text
PANEL
├── Cfg
│       ├── AsButton (BOOL)          Is a button
│       ├── AsLamp (BOOL)            With a lamp
│       ├── AsSwitch (BOOL)          Is a switch button
│       ├── AsKey (BOOL)             Is a key switch
│       ├── IsSafe (BOOL)            Safety device. HMI command is disabled
│       └── LampColor (eLampColor)   Color of lamp for HMI
├── Cmd
│       ├── ButtonOn (BOOL)          External command for button
│       └── LightOn (BOOL)           Command for light
├── Sta
│       ├── Button (BOOL)            Value of button
│       ├── Lamp (BOOL)              Value of lamp
│       ├── Switch_Left (BOOL)       Switch is in left position
│       └── Switch_Right (BOOL)      Switch is in right position
└── Value (BOOL)                     Operator command state
```

## Enum

### eLampColor

| Value | Name | Description |
|---------|---------|---------|
| 0 | NoColor | Not defined |
| 1 | White | White lamp |
| 2 | Green | Green lamp |
| 3 | Red | Red lamp |
| 4 | Blue | Blue lamp |
| 9 | ES | Emergency stop indication for IAG |

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| Panel_ButtonLight | Configure a push button with lamp |
| Panel_ButtonLight_Slave | Add additional button and lamp |
| Panel_ButtonLight_ES | Configure an emergency stop indication |
| Panel_ButtonLight_Set | Configure a safety reset button |
| Panel_Switch_2Pos | Configure a two-position selector switch |
| Panel_Switch_3Pos | Configure a three-position selector switch |

## Panel_ButtonLight

### Variables

| Name | In/Out | Data Type | Comment |
|---------|---------|---------|---------|
| ENO | Output | BOOL | Config is enabled |
| MyPanel | In/Out | OBJ\PANEL\BASE | |
| Enabled | Input | BOOL | Object is used |
| IO_Button | Input | BOOL | Button value |
| IsNC | Input | BOOL | Normally closed contact |
| IsSafe | Input | BOOL | Safety device. HMI command is disabled |
| IO_Lamp | Output | BOOL | Light command |
| Color | Input | OBJ\PANEL\eLampColor | Lamp color |
| TestLamp | Input | BOOL | Test lamp |

### Function

Configure a push button and lamp.

## Panel_ButtonLight_Slave

### Variables

| Name | In/Out | Data Type | Comment |
|---------|---------|---------|---------|
| ENO | Output | BOOL | Config is enabled |
| MyPanel | In/Out | OBJ\PANEL\BASE | |
| Enabled | Input | BOOL | Object is used |
| IO_Button | Input | BOOL | Button value |
| IsNC | Input | BOOL | Normally closed contact |
| IsSafe | Input | BOOL | Safety device. HMI command is disabled |
| IO_Lamp | Output | BOOL | Light command |
| Color | Input | OBJ\PANEL\eLampColor | Lamp color |
| TestLamp | Input | BOOL | Test lamp |

### Function

Associate additional physical buttons and lamps with an existing PANEL object.

## Panel_ButtonLight_ES

### Variables

| Name | In/Out | Data Type | Comment |
|---------|---------|---------|---------|
| ENO | Output | BOOL | Config is enabled |
| MyPanel | In/Out | OBJ\PANEL\BASE | |
| Enabled | Input | BOOL | Object is used |
| IO_Button | Input | BOOL | Button value |
| IO_Lamp | Output | BOOL | Light command |
| TestLamp | Input | BOOL | Test lamp |

### Function

Configure an emergency stop device for indication and visualization.

## Panel_ButtonLight_Set

### Variables

| Name | In/Out | Data Type | Comment |
|---------|---------|---------|---------|
| ENO | Output | BOOL | Config is enabled |
| MyPanel | In/Out | OBJ\PANEL\BASE | |
| Enabled | Input | BOOL | Object is used |
| IO_Button | Input | BOOL | Button value |
| IO_Lamp | Output | BOOL | Light command |
| S_ES | Input | BOOL | Emergency stop of the machine |
| S_ErrorFB | Input | BOOL | Safety block in fault |
| S_NeedReset | Input | BOOL | Safety need reset |
| TestLamp | Input | BOOL | Test lamp |

### Function

Configure a safety reset button with lamp feedback.

## Panel_Switch_2Pos

### Variables

| Name | In/Out | Data Type | Comment |
|---------|---------|---------|---------|
| ENO | Output | BOOL | Config is enabled |
| MyPanel | In/Out | OBJ\PANEL\BASE | |
| Enabled | Input | BOOL | Object is used |
| IO_Input | Input | BOOL | Switch input |
| Invert | Input | BOOL | Invert switch position |
| Lamp_Used | Input | BOOL | Enable lamp output |
| IO_Lamp | Output | BOOL | Light command |
| Color | Input | OBJ\PANEL\eLampColor | Lamp color |
| TestLamp | Input | BOOL | Test lamp |

## Panel_Switch_3Pos

### Variables

| Name | In/Out | Data Type | Comment |
|---------|---------|---------|---------|
| ENO | Output | BOOL | Config is enabled |
| MyPanel | In/Out | OBJ\PANEL\BASE | |
| Enabled | Input | BOOL | Object is used |
| IO_Left | Input | BOOL | Left position input |
| IO_Right | Input | BOOL | Right position input |
| IsNC | Input | BOOL | Invert switch position |
| Lamp_Used | Input | BOOL | Enable lamp output |
| IO_Lamp | Output | BOOL | Light command |
| Color | Input | OBJ\PANEL\eLampColor | Lamp color |
| TestLamp | Input | BOOL | Test lamp |

# Sample Programming

Create one OBJ\PANEL\BASE variable for each machine function.

# IAG

The IAG displays the configured device type, selector position, button state, and lamp color.
