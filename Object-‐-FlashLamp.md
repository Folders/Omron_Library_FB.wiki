# Description of object

The **FlashLamp** object is designed to manage flashing lamps with different hardware configurations and predefined effects. It operates similarly to the **Buzzer** object, with priority-based effect selection.

FlashLamp supports multiple hardware models:
- XVU (Schneider Harmony)
- BNI (Balluff)
- Modlight (Murr)
- Generic (3 RGB outputs)
Each configuration adapts to the specific communication and control protocol required for the respective hardware.


The system is managed through three main function blocks:

- **FlashLamp_Apply**: Defines the color, effect, and rank of a flashing lamp instance. When multiple instances are active on the same object, the instance with the lowest rank is applied.
- **FL_ColorEffect**: A set of 16 predefined models combining:
   - Color: Red, Blue, Green, Orange
   - Effect: Steady, Flashing, Rotating, Blinking
   - Provides quick and easy effect configuration without manual parameterization.
- **FlashLamp_Link**: Allows a Slave lamp to replicate the effect of a Master lamp while maintaining the priority system.

The FlashLamp object provides a structured and scalable approach to managing visual alerts in industrial automation systems.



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

class eColor{
<<enumeration>>
1: Red
2: Lime
3: Yellow
4: Blue
5: Fuchsia
6: Aqua
7: White
8: Black
32: NoUpdate
}

class eEffect{
<<enumeration>>
0: Off
1: Steady
2: Flashing
3: Blinking
4: FastBlinking
5: Rotating
6: Level
}

class FlashLamp_Config_XVU
FlashLamp_Config_XVU: ⇥ bool Commissioning
FlashLamp_Config_XVU: ↦ bool Output
FlashLamp_Config_XVU: ⇆ MyFlashLamp(FLASHLAMP)

class FlashLamp_Config_RGB
FlashLamp_Config_RGB: ⇥ bool Commissioning
FlashLamp_Config_RGB: ↦ bool Red
FlashLamp_Config_RGB: ↦ bool Green
FlashLamp_Config_RGB: ↦ bool Blue
FlashLamp_Config_RGB: ⇆ MyFlashLamp(FLASHLAMP)


class FlashLamp_Config_BNI_Nstacks
FlashLamp_Config_BNI_Nstacks: ⇥ bool Commissioning
FlashLamp_Config_BNI_Nstacks: ↦ BYTE[0..1] Output
FlashLamp_Config_BNI_Nstacks: ⇆ MyFL_Up(FLASHLAMP)
FlashLamp_Config_BNI_Nstacks: ⇆ MyFL_Middle(FLASHLAMP)
FlashLamp_Config_BNI_Nstacks: ⇆ MyFL_Low(FLASHLAMP)

namespace WithLevel {

    class FlashLamp_Config_Modlight_Nstacks{
    FlashLamp_Config_Modlight_Nstacks: ⇥ bool Commissioning
    FlashLamp_Config_Modlight_Nstacks: ↦ byte[24] Data
    FlashLamp_Config_Modlight_Nstacks: ⇆ MyFL_Stack1(FLASHLAMP)
    FlashLamp_Config_Modlight_Nstacks: ⇆ MyFL_Stack2(FLASHLAMP)
    FlashLamp_Config_Modlight_Nstacks: ⇆ MyFL_StackN(FLASHLAMP)
    }

    class FlashLamp_Level{
    FlashLamp_Level: ⇥ REAL Progress
    FlashLamp_Level: ⇥ USINT Rank
    FlashLamp_Level: ⇥ eColor ColorFilling
    FlashLamp_Level: ⇥ eColor ColorEmpty
    FlashLamp_Level: ⇆ MyFL_Stack1(FLASHLAMP)
    FlashLamp_Level: ⇆ MyFL_Stack2(FLASHLAMP)
    }
}

class FlashLamp_Link
FlashLamp_Link: ⇥ bool Enabled
FlashLamp_Link: ⇆ MyMaster(FLASHLAMP)
FlashLamp_Link: ⇆ MySlave(FLASHLAMP)


class FlashLamp_Apply
FlashLamp_Apply: ⇥ USINT Rank
FlashLamp_Apply: ⇥ eColor Color
FlashLamp_Apply: ⇥ eEffect Effect
FlashLamp_Apply: ⇆ MyFlashLamp(FLASHLAMP)

class FL_ColorEffect
FL_ColorEffect: ⇥ USINT Rank
FL_ColorEffect: ⇆ MyFlashLamp(FLASHLAMP)


    FlashLamp_Config_XVU <..> FLASHLAMP
    FlashLamp_Config_RGB <..> FLASHLAMP
    FlashLamp_Config_BNI_Nstacks<..> FLASHLAMP
    FlashLamp_Config_Modlight_Nstacks <..> FLASHLAMP

    FlashLamp_Link  <--  FlashLamp_Config_XVU
    FlashLamp_Link -->  FlashLamp_Config_RGB 

    FLASHLAMP<-- FlashLamp_Apply
    FLASHLAMP<-- FL_ColorEffect
    FLASHLAMP<-- FlashLamp_Level
```

## Structure
General structure
``` 
FLASHLAMP  
├── Cfg (OBJ\Flashlamp_Config)  
│    ├── IsSchneider (BOOL)        - Schneider Harmony configuration  
│    ├── IsBalluf (BOOL)           - Balluff configuration  
│    ├── IsRGB (BOOL)              - Generic RGB configuration  
│    └── IsMurr (BOOL)             - Murr Modlight configuration  
├── Cmd (OBJ\Flashlamp_Command)  
│    ├── Color (OBJ\eColor)        - Choose the color of the light  
│    ├── Effect (OBJ\eEffect)      - Choose the status of the light  
│    └── Progress (REAL)           - Define level in filling mode [0..100%]  
├── Sta (OBJ\Flashlamp_Status)  
│    ├── Enabled (BOOL)            - Flash lamp is used  
│    ├── Ready (BOOL)              - Flash lamp is ready to work  
│    ├── Fault (BOOL)              - Flash lamp can't display the command  
│    ├── Commissioning (BOOL)      - Flash lamp is in commissioning mode  
│    └── LevelMode (BOOL)          - Flash lamp is in level mode  
└── Xch (OBJ\Flashlamp_Exchange)  
     └── Rank (USINT)              - Current priority level (Priority on low number)  
```

## **Precautions for Correct Use**

- Ensure that the selected hardware configuration matches the actual device used (Schneider, Balluff, Murr, or Generic RGB).
- Verify that only one hardware configuration flag is set to **TRUE** to avoid conflicting settings.
- When using **FlashLamp_Apply**, ensure that rank values are properly managed. Lower rank values take priority over higher ones.
- Avoid setting multiple instances of **FlashLamp_Apply** with the same rank on the same object, as behavior may become unpredictable.
- When using **FL_ColorEffect**, ensure that the predefined effects match the application requirements.
- In level mode, the **Progress** parameter should be within the range of **0 to 100%** to ensure proper brightness or effect display.
- Regularly monitor the **Fault** status in **Flashlamp_Status** to detect any hardware or communication issues.
- When commissioning, set the **Commissioning** flag to **TRUE** to test and calibrate the lamp behavior before normal operation.

> [!WARNING]
> When applying a **level effect** to a **Modlight configuration**, ensure that it is applied to the **first stack** of the module.
> - If the level effect has a **higher priority**, it will be activated and will **disable all other stacks**.
> - Lower priority effects on different stacks will be overridden when a higher priority level effect is active.

## IAG
Insert image of available IAGs here

***

# Function and Function Blocks (FB)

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
| **Buzzer_UserEffect**       | Effect        | Reproduces the **ON/OFF pattern** of the **`Sound`** input as long as **`Active`** is `TRUE`.        |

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

