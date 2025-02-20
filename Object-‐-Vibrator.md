# Description of object

The **VIBRATOR** object is designed to control vibrating bowls or vibrating rails. It provides multiple configurations and control options to adapt to different applications. This object consists of configuration blocks, functional control blocks, and parameter management blocks.

The configuration is done through three different blocks:
- **Vibrator_Config_Analog** allows simple control using an analog output for speed modulation and a digital output for activation.
- **Vibrator_Config_Sinus** generates a sinusoidal signal on the analog output while using a digital output for activation.
- **Vibrator_Config_MFS268** interfaces with the **MFS268 Reovib drive**, allowing parameter adjustments and advanced control.

The vibrator is controlled using two function blocks:
- **Vibrator_CmdCoil** starts the vibrator with a speed input. When activated, the output signal for activation is set.
- **Vibrator_Power** enables the power output in all cases. If **CmdCoil** is not active, the activation output remains ON but with a **0 analog setpoint** to reduce relay wear.

The management of drive parameters is handled by three function blocks:
- **Vibrator_GetParam** reads a selected parameter.
- **Vibrator_SetParam** writes a selected parameter.
- **Vibrator_ParamFollow** links a variable to a drive parameter, ensuring automatic updates upon value changes.

These function blocks provide a **flexible and efficient** control system for vibrating mechanisms, optimizing **performance and longevity**.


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

    class Vibrator_Config_Analog {
        + BOOL ENO
        + VIBRATOR MyVibrator
        + BOOL Enable
        + REAL MaxSpeed
        + BOOL DigitalOutput
        + REAL AnalogOutput
    }

    class Vibrator_Config_Sinus {
        + BOOL ENO
        + VIBRATOR MyVibrator
        + BOOL Enable
        + REAL Frequency
        + REAL Amplitude
        + BOOL DigitalOutput
        + REAL AnalogOutput
    }

    class Vibrator_CmdCoil {
        + BOOL ENO
        + VIBRATOR MyVibrator
        + BOOL Start
        + REAL Speed
    }

    class Vibrator_Power {
        + BOOL ENO
        + VIBRATOR MyVibrator
        + BOOL PowerEnable
    }
    
namespace WithConfig {
    class Vibrator_Config_MFS268 {
        + BOOL ENO
        + VIBRATOR MyVibrator
        + BOOL Enable
        + INT DriveAddress
        + REAL MaxSpeed
    }

    class Vibrator_GetParam {
        + BOOL ENO
        + VIBRATOR MyVibrator
        + INT ParamID
        + REAL Value
    }

    class Vibrator_SetParam {
        + BOOL ENO
        + VIBRATOR MyVibrator
        + INT ParamID
        + REAL Value
    }

    class Vibrator_ParamFollow {
        + BOOL ENO
        + VIBRATOR MyVibrator
        + INT ParamID
        + REAL Variable
    }
}
    Vibrator_Config_Analog <..> VIBRATOR
    Vibrator_Config_Sinus <..> VIBRATOR 
    Vibrator_Config_MFS268 <..> VIBRATOR 
    VIBRATOR <-- Vibrator_CmdCoil
    VIBRATOR <-- Vibrator_Power
    Vibrator_Config_MFS268 --> Vibrator_GetParam
    Vibrator_Config_MFS268 <-- Vibrator_SetParam
    Vibrator_Config_MFS268 <--> Vibrator_ParamFollow


```

## Structure
General structure
``` 
VIBRATOR  
├── Cfg (OBJ\Vibrator_Config)  
│    ├── IsBowl (BOOL)             - Is a vibrating bowl  
│    ├── IsLinear (BOOL)           - Is a vibrating rail  
│    └── AsParameter (BOOL)        - Vibrating drive has parameters  
├── Cmd (OBJ\Vibrator_Command)  
│    ├── Run (BOOL)                - Order to run  
│    ├── SoftPower (BOOL)          - Power the vibrator  
│    ├── Power (REAL)              - Power command [%]  
│    └── Frequency (REAL)          - Frequency [Hz]  
├── Sta (OBJ\Vibrator_Status)  
│    ├── Enabled (BOOL)            - Vibrator is on machine (for option)  
│    ├── Powered (BOOL)            - Vibrator has power  
│    ├── Running (BOOL)            - Vibrator is running  
│    ├── Ready (BOOL)              - Ready to read/write parameter  
│    ├── Busy (BOOL)               - Busy reading/writing parameter  
│    ├── Done (BOOL)               - Read/write command is done  
│    ├── Fault (BOOL)              - Vibrator in fault  
│    ├── Acknowledge (BOOL)        - Fault is acknowledged  
│    ├── Commissioning (BOOL)      - Vibrator is in commissioning mode  
│    └── Current (REAL)            - Actual output current [%]  
├── Msg (OBJ\Vibrator_Message)  
│    ├── TooMuchConfig (BOOL)      - More than one configuration block detected  
│    ├── Overload (BOOL)           - Overload detected  
│    ├── ShortCircuit (BOOL)       - Short circuit detected  
│    ├── OverVoltage (BOOL)        - Overvoltage detected  
│    ├── CurrentSpike (BOOL)       - Current spike detected  
│    └── SensorFault (BOOL)        - Sensor fault detected  
└── Xch (OBJ\Vibrator_Exchange)  
     ├── Order (BOOL)              - Order to read/write a parameter  
     ├── Read (BOOL)               - Order to read a parameter  
     ├── Write (BOOL)              - Order to write a parameter  
     ├── Done (BOOL)               - Handshake of done given by a function  
     ├── Code (WORD)               - Code of command - Check datasheet  
     ├── Value (WORD)              - Value to write in the parameter code  
     ├── IdCurrent (SINT)          - ID from current request  
     └── IdMax (SINT)              - Number of command FB
```

### **Precautions for Correct Use**  

To ensure proper operation and durability of the **VIBRATOR** system, follow these precautions:  

- Only **one configuration block** should be instantiated per vibrator.  
- Ensure the correct **drive type** and **control mode** match the hardware specifications.  
- Ensure **frequency** and **power values** are within the allowed range to prevent damage.  
- Use a **stable power supply** and avoid excessive relay switching to reduce mechanical wear.  
- Monitor the **Vibrator_Message** structure for faults such as overload, short circuit, overvoltage, current spikes, and sensor failures.  
- **Commissioning mode** should be used only for setup and testing, then disabled for normal operation.   

## IAG
Insert image of available IAGs here

# Function and Function Blocks (FB)

| **Function Block**        | **Category** | **Description**                                                                                     |
|----------------------------|-------------|-----------------------------------------------------------------------------------------------------|
| **Buzzer_Config**           | Configuration | Configures the buzzer, enabling or disabling operation and setting commissioning mode.               |


***

## Vibrator_Config_Analog
The **Vibrator_Config_Analog** function block configures a vibrator controlled through an analog output. It allows defining the maximum analog value, selecting whether the vibrator is a bowl or a linear rail, and enabling commissioning mode.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyVibrator:2
    Enable:1 ENO:1
    MaxAnalog:1 Cmd_Run:1
    IsBowl:1 Cmd_Speed:1
    Commissioning:1 space
end
```

### Variables
| Name         | In/Out  | Data Type     | Initial Value | Comment                          |
|-------------|--------|--------------|--------------|----------------------------------|
| **ENO**     | Output  | BOOL         | False        | Config used                     |
| **MyVibrator** | In/Out  | OBJ\VIBRATOR | -            | Object                          |
| **Enabled** | Input   | BOOL         | False        | Vibrator is used                |
| **MaxAnalog** | Input   | REAL         | 4000         | Maximum analog value for 100% [DA max] |
| **IsBowl**  | Input   | BOOL         | True         | It's a bowl or a linear rail?   |
| **Commissioning** | Input   | BOOL   | False        | Put vibrator in commissioning   |
| **Cmd_Run** | Output  | BOOL         | False        | Command to run                  |
| **Cmd_Speed** | Output | INT         | False        | Speed setpoint [0..MaxAnalog]   |

### Function
The **Vibrator_Config_Analog** block initializes the vibrator configuration with an analog output. It sets the **maximum analog value** and determines whether the vibrator operates as a **bowl** or **linear rail**. The commissioning mode can be activated for setup and testing. The block provides outputs for **command activation** and **speed control**.

This configuration is required before using any command function blocks related to the vibrator.

### Precautions for Correct Use
- Ensure that **only one instance** of **Vibrator_Config** is used per vibrator.  
- The **MaxAnalog** value should match the **controller's digital-to-analog (DA) range** to ensure proper scaling.  
- Set **IsBowl** correctly to define whether the system controls a **bowl** or **linear rail**.  
- **Commissioning mode** should only be used during setup; disable it for normal operation.  
- The vibrator should be **enabled** before issuing commands; otherwise, outputs will remain inactive.  
- Ensure that the analog output is connected to a **compatible drive** to prevent signal mismatches.  
- When changing parameters, ensure that the system is **powered and ready** to apply settings correctly.  
- If multiple configuration blocks are instantiated, the **TooMuchConfig** error may be triggered in **Vibrator_Message**.  


***

## Vibrator_Config_Sinus
The **Vibrator_Config_Sinus** function block configures a vibrator controlled through an analog output, generating a sinusoidal signal based on the **frequency setpoint**. This configuration is necessary to operate the vibrator in **sinusoidal mode**.  

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyVibrator:2
    Enable:1 ENO:1
    MaxAnalog:1 Cmd_Run:1
    IsBowl:1 Cmd_Speed:1
    Commissioning:1 space
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|-------------|------------|---------------|--------------------------------------|
| **ENO**     | Output     | BOOL          | Block executed successfully          |
| **MyMaster**| In/Out     | OBJ\BUZZER    | Reference to the **Master Buzzer** object |
| **MyBuzzer**| In/Out     | OBJ\BUZZER    | Reference to the **Slave Buzzer** object |
| **Enabled** | Input      | BOOL          | Enable or disable the buzzer         |
| **Output**  | Output     | BOOL          | Output used to activate the buzzer   |


### Function
The **Vibrator_Config_Sinus** block initializes the vibrator configuration using **sinusoidal control**. Instead of a standard analog output, this block generates a **sinusoidal signal** based on the **frequency setpoint**. The **MaxAnalog** parameter defines the amplitude of the sinusoidal output.  

This configuration is required before using any command function blocks related to the vibrator.

### Precautions for Correct Use
- Ensure that **only one instance** of **Vibrator_Config** is used per vibrator.  
- The **MaxAnalog** value should match the **controller's digital-to-analog (DA) range** to ensure proper scaling.  
- Set **IsBowl** correctly to define whether the system controls a **bowl** or **linear rail**.  
- **Commissioning mode** should only be used during setup; disable it for normal operation.  
- The vibrator should be **enabled** before issuing commands; otherwise, outputs will remain inactive.  
- Ensure that the analog output is connected to a **compatible drive** to prevent signal mismatches.  
- When changing parameters, ensure that the system is **powered and ready** to apply settings correctly.  
- If multiple configuration blocks are instantiated, the **TooMuchConfig** error may be triggered in **Vibrator_Message**.  
  

***

## Vibrator_Config_MFS268
The **Vibrator_Config_MFS268** function block configures a vibrator controlled through the **MFS268 Reovib drive**. It enables communication via **Ethernet/IP (EIP)**, managing both input and output data exchanges for precise vibrator control.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyVibrator:2
    Enable:1 ENO:1
    Data_IN:1 Data_OUT:1
    IsBowl:1 space
    Commissioning:1 space
end
```

### Variables

| Name            | In/Out  | Data Type              | Initial Value | Comment                           |
|----------------|--------|-----------------------|--------------|-----------------------------------|
| **ENO**        | Output  | BOOL                  | False        | Config used                      |
| **MyVibrator** | In/Out  | OBJ\VIBRATOR          | -            | Object                           |
| **Enabled**    | Input   | BOOL                  | False        | Vibrator is used                 |
| **Data_IN**    | Input   | ARRAY[0..3] OF WORD   | False        | EIP input data                    |
| **Data_OUT**   | Output  | ARRAY[0..3] OF WORD   | False        | EIP output data                   |
| **IsBowl**     | Input   | BOOL                  | True         | It's a bowl or a linear rail?     |
| **Commissioning** | Input   | BOOL               | False        | Put vibrator in commissioning     |


### Function
The **Vibrator_Config_MFS268** block configures the vibrator for operation with the **MFS268 Reovib drive**, using **Ethernet/IP (EIP)** communication. It allows reading and writing **drive parameters**, sending control commands, and retrieving status information.  

The **Data_IN** array contains input data received from the drive, while **Data_OUT** manages the commands sent to the drive.

This configuration must be set up before any command function blocks are used to control the vibrator.

### Precautions for Correct Use
- **Only one instance** of **Vibrator_Config_MFS268** should be instantiated per vibrator.  
- Ensure the **EIP communication** is correctly configured and that the **drive is properly connected**.  
- The **Data_IN** and **Data_OUT** arrays should be **properly mapped** to avoid miscommunication.  
- The **IsBowl** parameter must be set correctly to determine whether the system controls a **bowl** or **linear rail**.  
- **Commissioning mode** should be used only for setup and disabled for normal operation.  
- Before enabling the vibrator, ensure the drive is **powered and in a ready state**.  
- If multiple configuration blocks are instantiated, the **TooMuchConfig** error may be triggered in **Vibrator_Message**.  

***

## Vibrator_CmdCoil
The **Vibrator_CmdCoil** function block is used to activate the vibrator with a specified **power level**. This block enables precise control over the vibrator’s operation, allowing dynamic adjustments based on system requirements.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyVibrator:2
    Order:1 ENO:1
    Power:1 space
    Enabled:1 space
end
```

### Variables
| Name            | In/Out  | Data Type     | Initial Value | Comment                           |
|----------------|--------|--------------|--------------|-----------------------------------|
| **ENO**        | Output  | BOOL         | False        | Order is enabled                 |
| **MyVibrator** | In/Out  | OBJ\VIBRATOR | -            | Object                           |
| **Order**      | Input   | BOOL         | False        | Activate the vibrator            |
| **Power**      | Input   | REAL         | False        | Power of the vibrator [%]        |
| **Enabled**    | Input   | BOOL         | True         | Enable the order (default TRUE)  |

### Function
The **Vibrator_CmdCoil** block is responsible for sending the **activation command** to the vibrator.  
- When **Order** is set to `TRUE`, the vibrator runs at the specified **Power** level.  
- The command is only processed if **Enabled** is `TRUE`.  
- If **Enabled** is `FALSE`, the command is ignored, preventing unintended activations.  

This function block ensures **efficient and controlled activation** of the vibrator.
 
### Precautions for Correct Use
- Ensure that a **configuration block** (**Vibrator_Config_Analog**, **Vibrator_Config_Sinus**, or **Vibrator_Config_MFS268**) is properly set before using this block.  
- This function should be used when **continuous power** is required, even if no activation is requested.  
- If **Power** is `FALSE`, the vibrator will be turned off, which may affect processes requiring **constant availability**.  
- Be cautious when using this function with **Vibrator_CmdCoil** to avoid unintended activations.  
- Ensure that the system's **power supply** can handle continuous operation of the vibrator.  

***

## Vibrator_GetParam

The **Vibrator_GetParam** function block is used to read a specific **parameter** from the vibrator drive. It retrieves the requested value and applies a **ratio transformation** if needed.


```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyVibrator:2
    Read:1 Done:1
    Code:1 Value:1
    Ratio:1 Fault:1
end
```

### Variables

| Name            | In/Out  | Data Type     | Initial Value | Comment                           |
|----------------|--------|--------------|--------------|-----------------------------------|
| **MyVibrator** | In/Out  | OBJ\VIBRATOR | -            | Object                           |
| **Read**       | Input   | BOOL         | False        | Order to read a parameter        |
| **Done**       | Output  | BOOL         | False        | Parameter is read                |
| **Code**       | Input   | WORD         | False        | Code of the parameter            |
| **Value**      | Output  | REAL         | False        | Read value                       |
| **Ratio**      | Input   | REAL         | 1.0          | Ratio of value                   |
| **Fault**      | Output  | BOOL         | False        | Error in data retrieval          |

### Function

The **Vibrator_GetParam** block reads a **parameter** from the vibrator drive using its **Code** and returns the corresponding **Value**.  
- The **Read** input triggers the read operation.  
- Once the parameter is retrieved, **Done** is set to `TRUE`.  
- The **Ratio** input allows scaling the value before outputting it.  
- If an error occurs during reading, the **Fault** output is set to `TRUE`.  

This function block is essential for monitoring and retrieving **real-time drive parameters**. 

### Precautions for Correct Use

- Ensure the **MFS268 Reovib drive** is properly configured before using this block.  
- The **Code** must match an existing parameter in the drive to avoid errors.  
- The **Read** input should be triggered only when a new value is required to avoid unnecessary communication loads.  
- The **Ratio** input should be set correctly to ensure proper scaling of the retrieved value.  
- If **Fault** is `TRUE`, check the **Code** and communication status of the drive.

***

## Vibrator_SetParam

The **Vibrator_SetParam** function block is used to write a specific **parameter** to the vibrator drive. It applies a **ratio transformation** before sending the value.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyVibrator:2
    Write:1 Done:1
    Code:1 Fault:1
    Value:1 space
    Ratio:1 space
end
```

### Variables

| Name            | In/Out  | Data Type     | Initial Value | Comment                           |
|----------------|--------|--------------|--------------|-----------------------------------|
| **MyVibrator** | In/Out  | OBJ\VIBRATOR | -            | Object                           |
| **Write**      | Input   | BOOL         | False        | Order to write a parameter       |
| **Done**       | Output  | BOOL         | False        | Parameter is written             |
| **Code**       | Input   | WORD         | False        | Code of the parameter            |
| **Value**      | Input   | REAL         | False        | New value of the parameter       |
| **Ratio**      | Input   | REAL         | 1.0          | Ratio of value                   |
| **Fault**      | Output  | BOOL         | False        | Error in data writing            |

### Function

The **Vibrator_SetParam** block writes a **parameter** to the vibrator drive using its **Code** and applies a **Ratio** to the input **Value** before transmission.  
- The **Write** input triggers the operation.  
- Once the parameter is successfully written, **Done** is set to `TRUE`.  
- If an error occurs, the **Fault** output is set to `TRUE`.  

This function block is essential for dynamically **modifying drive parameters** in real time.

### Precautions for Correct Use

- Ensure the **MFS268 Reovib drive** is properly configured before using this block.  
- The **Code** must match an existing parameter in the drive to avoid writing errors.  
- The **Write** input should be used carefully to avoid unintended modifications.  
- The **Ratio** input should be set correctly to ensure proper scaling of the written value.  
- If **Fault** is `TRUE`, verify the **Code**, communication status, and parameter constraints.  

***

## Vibrator_ParamFollow

The **Vibrator_ParamFollow** function block automatically updates a **drive parameter** when the linked variable **Value** changes. It ensures real-time synchronization between the control system and the vibrator drive.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyVibrator:2
    Enable:1 ENO:1
    Value:2
    Code:1 space
    Ratio:1 space
end
```

### Variables

| Name            | In/Out  | Data Type     | Initial Value | Comment                           |
|----------------|--------|--------------|--------------|-----------------------------------|
| **ENO**        | Output  | BOOL         | False        | Checking for update              |
| **MyVibrator** | In/Out  | OBJ\VIBRATOR | -            | Object                           |
| **Enable**     | Input   | BOOL         | False        | Update value if needed           |
| **Value**      | In/Out  | REAL         | False        | New value of the parameter       |
| **Code**       | Input   | WORD         | False        | Code of the parameter            |
| **Ratio**      | Input   | REAL         | 1.0          | Ratio of value                   |


### Function

The **Vibrator_ParamFollow** block continuously monitors **Value** and updates the **drive parameter** whenever a change is detected.  
- When **Enable** is `TRUE`, the block checks for modifications in **Value**.  
- If a change is detected, the parameter identified by **Code** is updated in the drive.  
- The **Ratio** input allows scaling the value before writing it to the drive.  
- The **ENO** output confirms that the update process is active.  

This function block ensures **automatic synchronization** of parameters, avoiding the need for manual updates.

### Precautions for Correct Use

- Ensure the **MFS268 Reovib drive** is properly configured before using this block.  
- The **Code** must match a valid parameter in the drive to ensure proper updates.  
- The **Enable** input must be `TRUE` for the block to monitor and update the parameter.  
- The **Ratio** input should be set correctly to prevent incorrect value scaling.  
- Frequent updates may affect system performance; use this block **only when real-time adjustments are necessary**.  

***

# Sample Programming
ToDo
