# Description of object
The **PNEUMATIC** object is a function block library designed to control pneumatic cylinders and valves in Sysmac Studio. It provides a structured approach to configuring, commanding, and monitoring pneumatic actuators.

The function blocks (FB) included in this library serve different purposes:
- **Configuration Blocks**: Define the behavior and physical characteristics of pneumatic components.
- **Command Blocks**: Allow users to send movement orders to the cylinders.
- **Status Monitoring**: Track the position and state of the cylinders.
- **Error Handling**: Detect and report possible faults.


## Bloc Diagram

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

class Pneu_Config_Cylinder_SimpleActing
Pneu_Config_Cylinder_SimpleActing : +bool IsIn
Pneu_Config_Cylinder_SimpleActing : +bool IsOut
Pneu_Config_Cylinder_SimpleActing : +bool Commissioning
Pneu_Config_Cylinder_SimpleActing : +goIn(bool)
Pneu_Config_Cylinder_SimpleActing : +goOut(bool)

class Pneu_Config_Cylinder_DoubleActing
Pneu_Config_Cylinder_DoubleActing : +bool IsIn
Pneu_Config_Cylinder_DoubleActing : +bool IsOut
Pneu_Config_Cylinder_DoubleActing : +bool Commissioning
Pneu_Config_Cylinder_DoubleActing : +goIn(bool)
Pneu_Config_Cylinder_DoubleActing : +goOut(bool)

class Pneu_Config_Valve
Pneu_Config_Valve : +bool IsIn
Pneu_Config_Valve : +bool IsOut
Pneu_Config_Valve : +bool Commissioning
Pneu_Config_Valve : +goIn(bool)
Pneu_Config_Valve : +goOut(bool)

    Pneu_Config_Cylinder_SimpleActing <..> PNEUMATIC
    Pneu_Config_Cylinder_DoubleActing <..> PNEUMATIC
    Pneu_Config_Valve <..> PNEUMATIC
    PNEUMATIC <-- Pneu_GoIn
    PNEUMATIC <-- Pneu_GoOut
    PNEUMATIC <-- Pneu_Coil
    PNEUMATIC <-- Pneu_Interlock
```

## Structure
General structure
``` 
PNEUMATIC
├── Cfg
│    ├── Done (BOOL)              Configuration is done
│    ├── SingleActing (BOOL)      Single-acting cylinders
│    ├── DoubleActing (BOOL)      Double-acting cylinders
│    ├── AsSensorOut (BOOL)       OUT position sensor
│    ├── AsSensorIn (BOOL)        IN position sensor
│    ├── OrderByFlank (BOOL)      Order by "flank"
│    └── OrderByCoil (BOOL)       Order by "coil"
├── Cmd
│    ├── GoIn (BOOL)              "Flank" order to go IN
│    ├── GoOut (BOOL)             "Flank" order to go OUT
│    ├── Output (BOOL)            "Coil" order
│    ├── Interlock_In (BOOL)      Interlock IN movement
│    └── Interlock_Out (BOOL)     Interlock OUT movement
├── Sta
│    ├── Enabled (BOOL)           Cylinder is used
│    ├── Ready (BOOL)             Cylinder is ready to work
│    ├── IsOut (BOOL)             Cylinder is OUT
│    ├── IsIn (BOOL)              Cylinder is IN
│    ├── Fault (BOOL)             Cylinder in fault
│    ├── SensorOut (BOOL)         OUT position sensor feedback
│    ├── SensorIn (BOOL)          IN position sensor feedback
│    ├── Commissioning (BOOL)     Commissioning mode
│    ├── MovingIn (BOOL)          Cylinder is moving IN
│    └── MovingOut (BOOL)         Cylinder is moving OUT
│    ├── Interlocked_In (BOOL)    Movement IN are interlocked
│    └── Interlocked_Out (BOOL)   Movement OUT are interlocked
└── Msg
     ├── MultiOrder (BOOL)        Both "Flank" and "Coil" orders received
     ├── TimeoutGoIn (BOOL)       Too much time to move IN
     ├── TimeoutGoOut (BOOL)      Too much time to move OUT
     └── TooMuchConfig (BOOL)     More than one config block
```

## Precautions for Correct Use

* Ensure that the correct configuration block is applied to each cylinder type.</li>
* Avoid sending simultaneous <strong>Flank</strong> and <strong>Coil</strong> orders.</li>
* Use commissioning mode to test movements before integrating into a final system.</li>
* Set appropriate timeouts to prevent overuse of air pressure.</li>

> [!WARNING]
> The commissioning order will disabled all order from `Pneu_GoIn`, `Pneu_GoOut` and `Pneu_Coil`.
> All order will be accepted only from the structure or the IAG.

## IAG
Insert image of available IAGs here

***

# Function and Function Blocks (FB)
| Function Block | Description |
|---------------|-------------|
| Pneu_Config_Cylinder_SimpleActing | Configures a single-acting cylinder. |
| Pneu_Config_Cylinder_DoubleActing | Configures a double-acting cylinder. |
| Pneu_Config_Valve | Configures a pneumatic valve. |
| Pneu_GoOut | Moves the cylinder OUT. |
| Pneu_GoIn | Moves the cylinder IN. |
| Pneu_Coil | Controls the cylinder as a coil. |
| Pneu_Interlock | Manages movement interlocking for pneumatic cylinders. |

***

## Pneu_Config_Cylinder_SimpleActing
Configures a **single-acting cylinder** with a return spring.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyPneu:2
    Out_Cmd:2
    Enable:1 ENO:1
    Timeout:1 space
    Out_SensorMounted:1 space
    Out_Sensor:1 space
    Out_MoveTime:1 space
    In_SensorMounted:1 space
    In_Sensor:1 space
    In_MoveTime:1 space
    Commissioning:1 space
end
```

### Variables
| Name | In/Out | Data Type | Description |
|------|--------|-----------|-------------|
| ENO | Output | BOOL | Enabled |
| MyPneu | In/Out | OBJ\PNEUMATIC | Reference to pneumatic object |
| Out_Cmd | In/Out | BOOL | Command to move cylinder in OUT position |
| Enable | Input | BOOL | Use the cylinder |
| Timeout | Input | TIME | Moving time maximum |
| Out_SensorMounted | Input | BOOL | Sensor for cylinder in position OUT is mounted |
| Out_Sensor | Input | BOOL | Sensor OUT position |
| Out_MoveTime | Input | TIME | Time to move in OUT position without sensor |
| In_SensorMounted | Input | BOOL | Sensor for cylinder in position IN is mounted |
| In_Sensor | Input | BOOL | Sensor IN position |
| In_MoveTime | Input | TIME | Time to move in IN position without sensor |
| Commissioning | Input | BOOL | Put cylinder in commissioning |

### Function
This function block configures a **single-acting cylinder** and defines its operational parameters.  
- If `Enable` is set to `TRUE`, the cylinder is ready to operate.  
- The `Out_Cmd` command moves the cylinder **OUT**, activating the output.  
- The `Out_Sensor` and `In_Sensor` provide feedback on the cylinder’s current position.  
- If **sensors are not mounted**, the movement is controlled using `Out_MoveTime` and `In_MoveTime`.  
- The `Timeout` input defines the maximum allowed time for movement before triggering a fault.  
- The `Commissioning` mode allows for manual testing of cylinder movements.

### Precautions for Correct Use
- Ensure that **SingleActing** is set to `TRUE` in **Cfg**.
- Verify the **OUT sensor** and **IN sensor** if they are mounted.
- Set an appropriate **Timeout** value to prevent excessive movement delays.
- Do not activate `Out_Cmd` while commissioning mode is enabled.

***

## Pneu_Config_Cylinder_DoubleActing
Configures a **double-acting cylinder** that uses air pressure for both IN and OUT movements.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyPneu:2
    Enable:1 ENO:1
    Timeout:1 space
    Out_Cmd:2
    Out_SensorMounted:1 space
    Out_Sensor:1 space
    Out_MoveTime:1 space
    In_Cmd:2
    In_SensorMounted:1 space
    In_Sensor:1 space
    In_MoveTime:1 space
    Commissioning:1 space
end
```

### Variables
| Name | In/Out | Data Type | Description |
|------|--------|-----------|-------------|
| ENO | Output | BOOL | Enabled |
| MyPneu | In/Out | OBJ\PNEUMATIC | Reference to pneumatic object |
| Enable | Input | BOOL | Use the cylinder |
| Timeout | Input | TIME | Moving time maximum |
| Out_Cmd | In/Out | BOOL | Command to move cylinder in OUT position |
| Out_SensorMounted | Input | BOOL | Sensor for cylinder in position OUT is mounted |
| Out_Sensor | Input | BOOL | Sensor OUT position |
| Out_MoveTime | Input | TIME | Time to move in OUT position without sensor |
| In_Cmd | In/Out | BOOL | Command to move cylinder in IN position |
| In_SensorMounted | Input | BOOL | Sensor for cylinder in position IN is mounted |
| In_Sensor | Input | BOOL | Sensor IN position |
| In_MoveTime | Input | TIME | Time to move in IN position without sensor |
| Commissioning | Input | BOOL | Put cylinder in commissioning |

### Function
This function block configures a **double-acting cylinder**, where air pressure is used to move the cylinder **OUT** and **IN**.  
- If `Enable` is set to `TRUE`, the cylinder is ready to operate.  
- The `Out_Cmd` command moves the cylinder **OUT**, while the `In_Cmd` moves it **IN**.  
- The `Out_Sensor` and `In_Sensor` provide feedback on the cylinder’s current position.  
- If **sensors are not mounted**, movement is controlled using `Out_MoveTime` and `In_MoveTime`.  
- The `Timeout` input defines the maximum allowed time for movement before triggering a fault.  
- The `Commissioning` mode allows for manual testing of cylinder movements.

### Precautions for Correct Use
- Ensure that **DoubleActing** is set to `TRUE` in **Cfg**.
- Verify the **OUT sensor** and **IN sensor** if they are mounted.
- Avoid activating `Out_Cmd` and `In_Cmd` at the same time.
- Set an appropriate **Timeout** value to prevent excessive movement delays.
- Use **Commissioning mode** for system calibration before full deployment.

***

## Pneu_Config_Valve
Configures a **pneumatic valve** for controlling air flow to a cylinder.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyPneu:2
    Out_Cmd:2
    Enable:1 ENO:1
    Out_MoveTime:1 space
    In_MoveTime:1 space
    Commissioning:1 space
end
```

### Variables
| Name | In/Out | Data Type | Description |
|------|--------|-----------|-------------|
| ENO | Output | BOOL | Enabled |
| MyPneu | In/Out | OBJ\PNEUMATIC | Reference to pneumatic object |
| Out_Cmd | In/Out | BOOL | Command to open valve |
| Enable | Input | BOOL | Use the valve |
| Out_MoveTime | Input | TIME | Time to open the valve |
| In_MoveTime | Input | TIME | Time to close the valve |
| Commissioning | Input | BOOL | Put cylinder in commissioning |

### Function
This function block configures a **pneumatic valve** that controls air supply to a connected cylinder.  
- If `Enable` is set to `TRUE`, the valve is active and can be controlled.  
- The `Out_Cmd` command opens the valve, allowing air to flow.  
- The `Out_MoveTime` and `In_MoveTime` define the duration required to fully open or close the valve.  
- The `Commissioning` mode allows for manual testing of valve operations.  

### Precautions for Correct Use
- Ensure that the valve is properly connected to the air supply.
- Avoid continuous activation of `Out_Cmd` without movement feedback.
- Set appropriate **Out_MoveTime** and **In_MoveTime** to prevent excessive air usage.
- Use **Commissioning mode** to verify valve functionality before integrating into automation systems.

***

## Pneu_GoIn
Moves the cylinder **IN** when activated.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyPneu:2
    GoIn:1 ENO:1
end
```

### Variables
| Name | In/Out | Data Type | Description |
|------|--------|-----------|-------------|
| ENO | Output | BOOL | Cylinder executes order and is in IN position |
| MyPneu | In/Out | OBJ\PNEUMATIC | Reference to pneumatic object |
| GoIn | Input | BOOL | Move the cylinder IN |

### Function
This function block moves the pneumatic cylinder to its **IN** position when `GoIn` is activated.  
- If `GoIn` is set to `TRUE`, the cylinder retracts to its **IN** position.  
- Once the cylinder reaches the **IN** position, `ENO` is set to `TRUE` indicating successful execution.  
- The `MyPneu` reference ensures proper interaction with the configured pneumatic system.

### Precautions for Correct Use
- Ensure that the **IN sensor** is functional to confirm proper positioning.
- Avoid activating `GoIn` while `GoOut` is also active.
- Verify the cylinder configuration to ensure it is compatible with **IN** movement.

***

## Pneu_GoOut
Moves the cylinder **OUT** when activated.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyPneu:2
    GoOut:1 ENO:1
end
```

### Variables
| Name | In/Out | Data Type | Description |
|------|--------|-----------|-------------|
| ENO | Output | BOOL | Cylinder executes order and is in OUT position |
| MyPneu | In/Out | OBJ\PNEUMATIC | Reference to pneumatic object |
| GoOut | Input | BOOL | Move the cylinder OUT |

### Function
This function block moves the pneumatic cylinder to its **OUT** position when `GoOut` is activated.  
- If `GoOut` is set to `TRUE`, the cylinder extends to its **OUT** position.  
- Once the cylinder reaches the **OUT** position, `ENO` is set to `TRUE` indicating successful execution.  
- The `MyPneu` reference ensures proper interaction with the configured pneumatic system.

### Precautions for Correct Use
- Ensure that the **OUT sensor** is functional to confirm proper positioning.
- Avoid activating `GoOut` while `GoIn` is also active.
- Verify the cylinder configuration to ensure it is compatible with **OUT** movement.

***

## Pneu_Coil
Controls the cylinder using a **coil-based** activation method.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyPneu:2
    Enable:1
    ENO:1
    Order:1
end
```

### Variables
| Name | In/Out | Data Type | Description |
|------|--------|-----------|-------------|
| ENO | Output | BOOL | Cylinder orders are set for "Coil" order |
| MyPneu | In/Out | OBJ\PNEUMATIC | Reference to pneumatic object |
| Order | Input | BOOL | Activate the cylinder |
| Enable | Input | BOOL | Enable the order (default at TRUE) |

### Function
This function block controls the pneumatic cylinder in **coil mode**, maintaining its position based on the state of `Order`.  
- If `Enable` is set to `TRUE`, the coil control is active.  
- When `Order` is set to `TRUE`, the cylinder is activated according to the configured mode.  
- The `ENO` output confirms that cylinder is working in coil miode.

### Precautions for Correct Use
- Ensure that `Enable` is properly set to control activation behavior.
- The `Order` input should be managed carefully to avoid unexpected cylinder movement.
- Verify the pneumatic configuration before applying the **coil mode** to avoid conflicts with other control methods.

***

## Pneu_Interlock
Manages movement **interlocking** for pneumatic cylinders.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyPneu:2
    Enterlock:1
    Interlocked:1
    Movement:1 space
    Disabled:1 space
end
```

### Variables
| Name | In/Out | Data Type | Description |
|------|--------|-----------|-------------|
| MyPneu | In/Out | OBJ\PNEUMATIC | Reference to pneumatic object |
| Interlock | Input | BOOL | Interlock order |
| Interlocked | Output | BOOL | Movements are interlocked |
| Movement | Input | OBJ\ePneu_Interlock | Movement selection |
| Disabled | Input | BOOL | Disabled interlock function in commissioning |

### Function
This function block manages the **interlocking** of pneumatic cylinder movements.  
- If `Interlock` is set to `TRUE`, the movements order are **blocked**, and `Interlocked` becomes `TRUE`.  
- The `Movement` input defines which motions are controlled by the interlock, it can be **GoIn**, **GoOut** and **Both**.  
- The `Disabled` input allows **bypassing** the interlock function during commissioning.  
- The `MyPneu` reference ensures correct linkage to the pneumatic system.

> [!TIP]  
> You can use multiple instances of **Pneu_Interlock** for the same cylinder if different interlock levels are needed.  
> For example, if a **process interlock** is already in place, you can add a **higher-level interlock** for safety purposes.

### Precautions for Correct Use
- Ensure that the `Interlock` logic is properly implemented to avoid unintended movement restrictions.
- Use `Disabled` only during **commissioning** to prevent interference in normal operations.
- Validate the `Movement` selection to ensure correct interlocking behavior.

***

# Sample Programming
ToDo