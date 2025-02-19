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

- **Priority Management**: Assign distinct `Rank` values to avoid interruptions. Lower `Rank` values take precedence.  
- **Sensor Integration**: Ensure `Sensor_Lock` and `Sensor_Run` are correctly configured to prevent false activations.  
- **Commissioning Mode**: Use only for setup or maintenance; it may bypass priority rules.  
- **Master-Slave Link**: Keep `Rank` values consistent and ensure the **Master Buzzer** can override the **Slave Buzzer**.  
- **Electrical Considerations**: Verify wiring, voltage, and regularly check for wear or faults.  
- **Concurrent Requests**: Prevent overlapping sounds by managing activation order via priority.  
- **System Responsiveness**: Check `Enabled` and `Ready` statuses if effects don’t activate; monitor logs for conflicts.  


> [!WARNING]
> Do not assign the same `Rank` value to multiple effect blocks, as this may cause unpredictable behavior and sound activation conflicts.

## IAG
Insert image of available IAGs here

***
| **Function Block**        | **Category** | **Description**                                                                                     |
|----------------------------|-------------|-----------------------------------------------------------------------------------------------------|
| **Buzzer_Config**           | Configuration | Configures the buzzer, enabling or disabling operation and setting commissioning mode.               |
| **Buzzer_Config_Slave**     | Configuration | Links a **Slave Buzzer** to a **Master Buzzer**, allowing the **Master** to control the **Slave**'s output. |
| **Buzzer_Continuous**       | Effect        | Generates a continuous sound as long as the **Active** input remains `TRUE`.                         |
| **Buzzer_1s**               | Effect        | Emits a sound for **1 second** if the **`Rank`** allows it.                                          |
| **Buzzer_2s**               | Effect        | Generates a **2-second pattern**: **1 second ON**, **1 second OFF**.                                 |
| **Buzzer_10ms**             | Effect        | Emits a **10-millisecond sound** if the **`Rank`** allows it.                                        |
| **Buzzer_3Beep_Short**      | Effect        | Generates **3 beeps of 0.5s** each over **5 seconds**.                                               |
| **Buzzer_3Beep_Long**       | Effect        | Generates **3 beeps of 0.5s** each over **10 seconds**.                                              |
| **Buzzer_UserEffect**       | Effect        | Reproduces the **ON/OFF pattern** of the **`Sound`** input as long as **`Active`** is `TRUE`.         |
| **Buzzer_Link**             | Synchronization | Connects two buzzer objects, forwarding commands from the **Master Buzzer** to the **Slave Buzzer** if the **Master's Rank** has priority. |

---

**Notes:**  
- All **effect blocks** require the **`Rank`** input for **priority management**.  
- The **priority system** ensures that **lower `Rank` values** represent **higher-priority effects**.  
- Use **Buzzer_UserEffect** for **custom sound patterns** based on user-defined **`Sound`** input signals.  

***

## Buzzer_Config
The **Buzzer_Config** function block initializes and configures the **BUZZER** object.  
It enables the buzzer, sets the commissioning mode if needed, and provides an output for sound activation.  

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyBuzzer:2
    Enable:1 ENO:1
    Commissioning:1 Output:1
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|-------------|------------|---------------|--------------------------------------|
| **ENO**     | Output     | BOOL          | Block executed successfully          |
| **MyBuzzer**| In/Out     | OBJ\BUZZER    | Reference to the **BUZZER** object   |
| **Enabled** | Input      | BOOL          | Enable or disable the buzzer         |
| **Commissioning** | Input | BOOL         | Activate commissioning mode          |
| **Output**  | Output     | BOOL          | Output used to activate the buzzer   |

### Function
- When **Enabled** is `TRUE`, the **Buzzer** is activated and ready to process sound commands.  
- If **Commissioning** is `TRUE`, the buzzer enters a special mode for testing and calibration.  
- The **Output** is set to `TRUE` when the buzzer is active.  
- The **ENO** output indicates whether the configuration has been applied successfully.

### Precautions for Correct Use
- Ensure the **MyBuzzer** object is correctly initialized before running this block.  
- The **Commissioning** mode should only be used for testing purposes, as it bypasses certain safety checks.

***

## Buzzer_Config_Slave
The **Buzzer_Config_Slave** function block configures a **Slave Buzzer** object and links it to a **Master Buzzer**.  
The **Slave Buzzer** will replicate the commands from the **Master Buzzer**, provided the master's effect has a **higher priority** (lower `Rank`).   

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyMaster:2
    MyBuzzer:2
    Enable:1 ENO:1
    space Output:1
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
- When **Enabled** is `TRUE`, the **Slave Buzzer** is configured and ready to follow commands from the **Master Buzzer**.  
- If the **Master Buzzer's Rank** is lower (higher priority) than the current effect in the **Slave Buzzer**, the sound command is forwarded.  
- The **Output** is set to `TRUE` when the buzzer is active.  
- The **ENO** output indicates whether the configuration has been applied successfully.

### Precautions for Correct Use
- Ensure the **MyMaster** and **MyBuzzer** objects are correctly initialized and assigned.  
- Avoid using the same **`Rank`** value across different effect blocks to prevent unpredictable behavior.  

***

## Buzzer_Continus
The **Buzzer_Continuous** function block activates the buzzer with a **continuous sound** as long as the **Active** input remains `TRUE`.  
The activation follows the **priority-based system**, where the effect is only triggered if its **`Rank`** is **lower than the currently active effect**.  

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyBuzzer:2
    Active:1 ENO:1
    Rank:1 space
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|-------------|------------|---------------|--------------------------------------|
| **ENO**     | Output     | BOOL          | Effect is activated                  |
| **MyBuzzer**| In/Out     | OBJ\BUZZER    | Reference to the **BUZZER** object   |
| **Active**  | Input      | BOOL          | Order to start the buzzer            |
| **Rank**    | Input      | USINT         | Priority of the order (lower number = higher priority) `[1..250]` |


### Function
1. When **Active** is set to `TRUE`, the block checks the **`Rank`** value against the **currently active effect**.  
2. If the **`Rank`** is **lower than the active effect**, the buzzer starts emitting a **continuous sound**.  
3. The buzzer remains active **as long as the `Active` input is `TRUE`**.  
4. The **ENO** output turns `TRUE` when the sound is **successfully activated**.  
5. The effect stops immediately when **`Active` is set to `FALSE`** or if another effect with a **higher priority** is triggered.  

### Precautions for Correct Use
- Do not assign the **same `Rank` value** to multiple effect blocks to avoid unpredictable behavior.  
- Use **continuous sound** only for applications where a **persistent alarm** is required.  
- Ensure the **`Rank`** value is set **within the allowed range** **`[1..250]`**.  

***

## Buzzer_Xs
The **Buzzer_Xs** function block activates the buzzer for a **X-second effect** consisting of:  
- **X/2 second ON**  
- **X/2 second OFF**

The effect follows the **priority-based system**, meaning it only activates if its **`Rank`** is **lower than the currently active effect**.  

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyBuzzer:2
    Active:1 ENO:1
    Rank:1 space
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|-------------|------------|---------------|--------------------------------------|
| **ENO**     | Output     | BOOL          | Effect is activated                  |
| **MyBuzzer**| In/Out     | OBJ\BUZZER    | Reference to the **BUZZER** object   |
| **Active**  | Input      | BOOL          | Order to start the buzzer            |
| **Rank**    | Input      | USINT         | Priority of the order (lower number = higher priority) `[1..250]` |


### Function
1. When **Active** is set to `TRUE`, the block checks its **`Rank`** against the **currently active effect**.  
2. If the **`Rank`** is **lower than the active effect**, the buzzer starts emitting the **X-second pattern**:  
   - **X/2 second ON** → **X/2 second OFF**  
3. The **ENO** output turns `TRUE` for the duration of the **X-second cycle**.  
4. If another effect with a **higher priority** is triggered during this time, the **x-second pattern** is interrupted.  
 

### Precautions for Correct Use
- Do not assign the **same `Rank` value** to multiple effect blocks to avoid unpredictable behavior.
- Ensure the **`Rank`** value is set **within the allowed range** **`[1..250]`**.  

***

## Buzzer_3beep_Short or Buzzer_3beep_Long
The **Buzzer_3Beep_Short** and **Buzzer_3Beep_Long** function blocks generate a **3-beep pattern** over a specified duration:  
- **Buzzer_3Beep_Short**: 3 beeps over **5 seconds**.  
- **Buzzer_3Beep_Long**: 3 beeps over **10 seconds**.  

Each beep lasts **0.5 seconds**, followed by a pause. The effect follows the **priority-based system**, meaning it will only activate if its **`Rank`** is **lower than the currently active effect**.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyBuzzer:2
    Active:1 ENO:1
    Rank:1 space
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|-------------|------------|---------------|--------------------------------------|
| **ENO**     | Output     | BOOL          | Effect is activated                  |
| **MyBuzzer**| In/Out     | OBJ\BUZZER    | Reference to the **BUZZER** object   |
| **Active**  | Input      | BOOL          | Order to start the buzzer            |
| **Rank**    | Input      | USINT         | Priority of the order (lower number = higher priority) `[1..250]` |


### Function
1. When **Active** is set to `TRUE`, the block checks its **`Rank`** against the **currently active effect**.  
2. If the **`Rank`** is **lower than the active effect**, the buzzer starts the **3-beep pattern**:  
   - **0.5 seconds ON** → **pause** → **0.5 seconds ON** → **pause** → **0.5 seconds ON**  
3. The total cycle duration is **5 seconds for `Buzzer_3Beep_Short`** and **10 seconds for `Buzzer_3Beep_Long`**.  
4. The **ENO** output remains `TRUE` throughout the cycle.  
5. If another effect with a **higher priority** is triggered during this time, the **beep sequence is interrupted**.  
 

### Precautions for Correct Use
- Do not assign the **same `Rank` value** to multiple effect blocks to avoid unpredictable behavior.
- Ensure the **`Rank`** value is set **within the allowed range** **`[1..250]`**.  

***

## Buzzer_UserEffect
The **Buzzer_UserEffect** function block provides a customizable sound pattern based on the **Sound** input signal.  
The buzzer will **mimic the shape of the `Sound` input** (ON/OFF pattern) as long as **`Active`** is `TRUE` and the **`Rank`** is **lower than the currently active effect**.  

This block allows **flexible, user-defined sound profiles**, making it ideal for applications requiring dynamic or custom alarm patterns.  

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyBuzzer:2
    Active:1 ENO:1
    Sound:1 space
    Rank:1 space
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|-------------|------------|---------------|--------------------------------------|
| **ENO**     | Output     | BOOL          | Effect is activated                  |
| **MyBuzzer**| In/Out     | OBJ\BUZZER    | Reference to the **BUZZER** object   |
| **Active**  | Input      | BOOL          | Order to start the buzzer            |
| **Sound**   | Input      | BOOL          | Sound shape to play                  |
| **Rank**    | Input      | USINT         | Priority of the order (lower number = higher priority) `[1..250]` |

### Function
1. When **Active** is set to `TRUE`, the block checks its **`Rank`** against the **currently active effect**.  
2. If the **`Rank`** is **lower than the active effect**, the **`Sound`** input signal directly controls the buzzer:  
   - **Sound = TRUE** → Buzzer ON  
   - **Sound = FALSE** → Buzzer OFF  
3. The buzzer **follows the ON/OFF pattern** defined by the **`Sound`** input as long as **`Active`** remains `TRUE`.  
4. The **ENO** output turns `TRUE` while the effect is active.  
5. If another effect with a **higher priority** is triggered during this time, the **user-defined pattern is interrupted**.  
 

### Precautions for Correct Use
- Do not assign the **same `Rank` value** to multiple effect blocks to avoid unpredictable behavior.
- The **`Sound` input signal** should not change too rapidly, as the buzzer may have limitations in switching speeds.  
- Ensure the **`Rank`** value is set **within the allowed range** **`[1..250]`**.  

***

# Sample Programming

The configuration of buzzers are:
![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/buzzer/config.png)


Theses effectes affect **General** AND **Zone1**:
![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/buzzer/general.png)


And these sound will be apply only on **Zone1**:
![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/buzzer/zone1.png)

