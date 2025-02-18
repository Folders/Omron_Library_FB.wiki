# Description of object
The **BUZZER** object is designed to control a buzzer using various sound patterns and durations. It consists of a configuration block and multiple effect blocks to produce sounds such as short beeps, continuous tones, and custom patterns.  

The activation of sound effects follows a **priority-based system**:  
- Each effect block has an input named **`Rank`**.  
- The **effect with the lowest `Rank` value** takes priority and can override any ongoing sound.  

This structure allows flexible and efficient sound signaling for various applications, such as alarms, notifications, and process indicators.  

The key features are :
- **Configurable Sound Effects**: 1s, 2s, 10ms, continuous, 3-beep, and more.  
- **Priority Management**: Effects with a lower `Rank` override those with a higher rank.  
- **Master-Slave Synchronization**: The **Buzzer_Link** component can synchronize sound patterns between two buzzers.  
- **Commissioning Mode**: Enables simplified testing and calibration during system setup.  

The **BUZZER** object provides a clear and reliable method to manage sound signals, ensuring that high-priority notifications are not masked by lower-priority sounds.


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

class Buzzer_Config
Buzzer_Config: +bool Commissioning
Buzzer_Config: +Buzzer(bool)


    Buzzer_Config <..> BUZZER
    BUZZER<-- Buzzer_Continus
    BUZZER<-- Buzzer_2s
    BUZZER<-- Buzzer_1s
    BUZZER<-- Buzzer_3beep_Long
    BUZZER<-- Buzzer_3beep_Short
    BUZZER<-- Buzzer_UserEffect
```

## Structure
General structure
``` 
BUZZER  
├── Cmd (OBJ\Buzzer_Command) 
│    ├── Sound (BOOL)              - Sound request  
│    ├── Rank (USINT)              - Current priority level (Priority on low number)  
│    ├── Sensor_Lock (BOOL)        - External sensor detection locked by a sensor  
│    └── Sensor_Run (BOOL)         - Request from sensor to buzz  
└── Sta (OBJ\Buzzer_Status)
     ├── Enabled (BOOL)            - Buzzer is used  
     ├── Ready (BOOL)              - Buzzer is ready to work  
     └── Commissioning (BOOL)      - Buzzer is in commissioning mode  

```

## Precautions for Correct Use

To ensure proper and safe operation of the **BUZZER** object, follow these precautions:

1. **Priority Management**  
   - Assign distinct `Rank` values for different sound effects to avoid unexpected interruptions.  
   - Lower `Rank` values take precedence, which means a **high-priority sound** should have a **lower `Rank` number**.  

2. **Sensor Integration**  
   - Make sure that the `Sensor_Lock` is correctly managed to prevent false activations from external sensors.  
   - When `Sensor_Run` is used, verify that the sensor logic is correctly configured to avoid continuous or unintended buzzing.  

3. **Commissioning Mode**  
   - Use commissioning mode only during system setup or maintenance.  
   - In commissioning mode, sound commands may not follow the usual priority rules, which can cause confusion if left active during normal operation.  

4. **Master-Slave Link**  
   - When using the **Buzzer_Link** component, confirm that the `Rank` assignments are consistent across both buzzers.  
   - Ensure the **Master Buzzer** can correctly override the **Slave Buzzer**'s effects when required.  

5. **Electrical Considerations**  
   - Ensure the buzzer output is correctly wired and meets the voltage/current specifications.  
   - Regularly check the buzzer hardware to avoid mechanical wear or electrical faults.  

6. **Concurrent Effect Requests**  
   - Avoid sending multiple sound requests simultaneously to prevent sound overlaps or erratic operation.  
   - If multiple effects are needed, use the priority mechanism to manage the activation order.  

7. **System Responsiveness**  
   - If sound effects are not activating as expected, verify that the **BUZZER** object's `Enabled` and `Ready` statuses are correctly set.  
   - Monitor system logs for messages indicating sensor lock conditions or command conflicts.  

By following these precautions, the **BUZZER** object will operate reliably and provide consistent sound signals in your system.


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
ToDo