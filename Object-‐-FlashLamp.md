# Object description

The **FlashLamp** object is designed to manage flashing lamps with different hardware configurations and predefined effects. It operates similarly to the **Buzzer** object, with priority-based effect selection.

FlashLamp supports multiple hardware models:
- XVU (Schneider Harmony)
- BNI (Balluff)
- Modlight (Murr)
- Generic (3 RGB outputs)
Each configuration adapts to the specific communication and control protocol required for the respective hardware.


The system is managed through three main function blocks:

- **FL_Apply**: Defines the color, effect, and rank of a flashing lamp instance. When multiple instances are active on the same object, the instance with the lowest rank is applied.
- **FL_ColorEffect**: A set of 16 predefined models combining:
   - Color: Red, Blue, Green, Orange
   - Effect: Steady, Flashing, Rotating, Blinking
   - Provides quick and easy effect configuration without manual parameterization.
- **FL_Link**: Allows a Slave lamp to replicate the effect of a Master lamp while maintaining the priority system.

The FlashLamp object provides a structured and scalable approach to managing visual alerts in industrial automation systems.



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

class FL_Config_XVU
FL_Config_XVU: ⇥ bool Commissioning
FL_Config_XVU: ↦ bool Output
FL_Config_XVU: ⇆ MyFlashLamp(FLASHLAMP)

class FL_Config_RGB
FL_Config_RGB: ⇥ bool Commissioning
FL_Config_RGB: ↦ bool Red
FL_Config_RGB: ↦ bool Green
FL_Config_RGB: ↦ bool Blue
FL_Config_RGB: ⇆ MyFlashLamp(FLASHLAMP)


class FL_Config_Virtual
FL_Config_Virtual: ⇥ bool Enable
FL_Config_Virtual: ⇥ bool Commissioning
FL_Config_Virtual: ⇆ MyFL(FLASHLAMP)

class FL_Config_Banner_ProIndicator
FL_Config_Banner_ProIndicator: ⇥ bool Enable
FL_Config_Banner_ProIndicator: ⇥ bool Commissioning
FL_Config_Banner_ProIndicator: ⇆ MyFL(FLASHLAMP)
FL_Config_Banner_ProIndicator: ⇆ IOL_Output_Data01(BYTE[0..1])
FL_Config_Banner_ProIndicator: ⇆ IOL_Output_Data02(BYTE[0..1])


class FL_Config_BNI_3stacks
FL_Config_BNI_3stacks: ⇥ bool Commissioning
FL_Config_BNI_3stacks: ↦ BYTE[0..1] Output
FL_Config_BNI_3stacks: ⇆ MyFL_Up(FLASHLAMP)
FL_Config_BNI_3stacks: ⇆ MyFL_Middle(FLASHLAMP)
FL_Config_BNI_3stacks: ⇆ MyFL_Low(FLASHLAMP)

namespace WithLevel {

    class FlashLamp_Config_Modlight_Nstacks{
    FlashLamp_Config_Modlight_Nstacks: ⇥ bool Commissioning
    FlashLamp_Config_Modlight_Nstacks: ↦ byte[24] Data
    FlashLamp_Config_Modlight_Nstacks: ⇆ MyFL_Stack1(FLASHLAMP)
    FlashLamp_Config_Modlight_Nstacks: ⇆ MyFL_Stack2(FLASHLAMP)
    FlashLamp_Config_Modlight_Nstacks: ⇆ MyFL_StackN(FLASHLAMP)
    }

    class FL_Level{
    FL_Level: ⇥ REAL Progress
    FL_Level: ⇥ USINT Rank
    FL_Level: ⇥ eColor ColorFilling
    FL_Level: ⇥ eColor ColorEmpty
    FL_Level: ⇆ MyFL_Stack1(FLASHLAMP)
    FL_Level: ⇆ MyFL_Stack2(FLASHLAMP)
    }
}

class FL_Link
FL_Link: ⇥ bool Enabled
FL_Link: ⇆ MyMaster(FLASHLAMP)
FL_Link: ⇆ MySlave(FLASHLAMP)


class FL_Apply
FL_Apply: ⇥ USINT Rank
FL_Apply: ⇥ eColor Color
FL_Apply: ⇥ eEffect Effect
FL_Apply: ⇆ MyFlashLamp(FLASHLAMP)

class FL_ColorEffect
FL_ColorEffect: ⇥ USINT Rank
FL_ColorEffect: ⇆ MyFlashLamp(FLASHLAMP)


    FL_Config_XVU <..> FLASHLAMP
    FL_Config_RGB <..> FLASHLAMP
    FL_Config_Virtual <..> FLASHLAMP
    FL_Config_Banner_ProIndicator <..> FLASHLAMP
    FL_Config_BNI_3stacks<..> FLASHLAMP
    FlashLamp_Config_Modlight_Nstacks <..> FLASHLAMP

    FL_Link  <--  FL_Config_XVU
    FL_Link -->  FL_Config_RGB 

    FLASHLAMP<-- FL_Apply
    FLASHLAMP<-- FL_ColorEffect
    FLASHLAMP<-- FL_Level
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
- When using **FL_Apply**, ensure that rank values are properly managed. Lower rank values take priority over higher ones.
- Avoid setting multiple instances of **FL_Apply** with the same rank on the same object, as behavior may become unpredictable.
- When using **FL_ColorEffect**, ensure that the predefined effects match the application requirements.
- In level mode, the **Progress** parameter should be within the range of **0 to 100%** to ensure proper brightness or effect display.
- Regularly monitor the **Fault** status in **Flashlamp_Status** to detect any hardware or communication issues.
- When commissioning, set the **Commissioning** flag to **TRUE** to test and calibrate the lamp behavior before normal operation.

> [!WARNING]
> When applying a **level effect** to a **Modlight configuration**, ensure that it is applied to the **first stack** of the module.
> - If the level effect has a **higher priority**, it will be activated and will **disable all other stacks**.
> - Lower priority effects on different stacks will be overridden when a higher priority level effect is active.

## IAG

Here is the test screen for flash lamps with the different possible actions.
In commissioning mode, it is possible to take control of the color and effect selection on the IAG:
![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/flashlamp/IAG.png)

***

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| **FL_Config_RGB** | Configures a flash lamp controlled by three RGB outputs. |
| **FL_Config_XVU** | Configures a Schneider Harmony XVUC29P lamp controlled by PWM. |
| **FL_Config_BNI_3stacks** | Configures a Balluff BNI IOL-8xx lamp with three IO-Link controlled segments. |
| **FL_Config_Modlight_Nstacks** | Configures a Murr MODLIGHT60 Pro lamp with 2 to 5 stack layers over IO-Link. |
| **FL_Config_Banner_ProIndicator** | Configures a Banner Pro Indicator controlled through IO-Link data. |
| **FL_Config_Virtual** | Configures a virtual flash lamp used as a common command source for linked lamps. |
| **FL_Link** | Applies the command of a Master flash lamp to a Slave flash lamp while respecting priorities. |
| **FL_Apply** | Applies a color and effect to a flash lamp with rank-based priority. |
| **FL_RedSteady** | Applies the predefined red steady effect. |
| **FL_RedFlashing** | Applies the predefined red flashing effect. |
| **FL_RedBlinking** | Applies the predefined red blinking effect. |
| **FL_RedRotating** | Applies the predefined red rotating effect. |
| **FL_BlueSteady** | Applies the predefined blue steady effect. |
| **FL_BlueFlashing** | Applies the predefined blue flashing effect. |
| **FL_BlueBlinking** | Applies the predefined blue blinking effect. |
| **FL_BlueRotating** | Applies the predefined blue rotating effect. |
| **FL_GreenSteady** | Applies the predefined green steady effect. |
| **FL_GreenFlashing** | Applies the predefined green flashing effect. |
| **FL_GreenBlinking** | Applies the predefined green blinking effect. |
| **FL_GreenRotating** | Applies the predefined green rotating effect. |
| **FL_OrangeSteady** | Applies the predefined orange steady effect. |
| **FL_OrangeFlashing** | Applies the predefined orange flashing effect. |
| **FL_OrangeBlinking** | Applies the predefined orange blinking effect. |
| **FL_OrangeRotating** | Applies the predefined orange rotating effect. |
| **FL_Level** | Displays a progressive level using two flash lamp stack objects. |

***

## FL_Config_RGB
This function block configures a flash lamp with **RGB outputs**. It allows independent control of the **Red, Green, and Blue** light outputs.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFlashLamp:2
    Enable:1 ENO:1
    Commissioning:1 Output_R:1
    space Output_G:1
    space Output_B:1
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|---------------|--------|----------------|----------------------------------|
| **ENO**       | Output | BOOL           | Config is enabled               |
| **MyFlashLamp** | In/Out | OBJ\FLASHLAMP | Flash lamp object               |
| **Enabled**   | Input  | BOOL           | Flash lamp is used              |
| **Commissioning** | Input | BOOL           | Put object in commissioning      |
| **Output_R**  | Output | BOOL           | Red light command               |
| **Output_G**  | Output | BOOL           | Green light command             |
| **Output_B**  | Output | BOOL           | Blue light command              |


### Function
- **Enabled**: Activates the flash lamp.
- **Commissioning**: Used to test and calibrate the lamp before normal operation.
- **Output_R, Output_G, Output_B**: Control the individual **RGB** light outputs.

This FB is specifically designed for **generic RGB configurations**, where three separate outputs control the red, green, and blue light sources.

### Precautions for Correct Use
- Ensure that the **RGB configuration** is correctly set in the **FlashLamp object** before applying this function block.
- The **Output_R, Output_G, and Output_B** signals should be connected to the appropriate hardware outputs.
- Use **Commissioning mode** to verify light activation before full integration.

***

## FL_Config_XVU
This function block configures a **Schneider Harmony XVUC29P** flash lamp. The **color and effect** are controlled through a **PWM output**.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFlashLamp:2
    Enable:1 ENO:1
    Commissioning:1 Output:1
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|---------------|--------|----------------|----------------------------------|
| **ENO**       | Output | BOOL           | Config is enabled               |
| **MyFlashLamp** | In/Out | OBJ\FLASHLAMP | Flash lamp object               |
| **Enabled**   | Input  | BOOL           | Flash lamp is used              |
| **Commissioning** | Input | BOOL           | Put object in commissioning      |
| **Output**    | Output | BOOL           | Output to command lamp          |

### Function
- **Enabled**: Activates the flash lamp.
- **Commissioning**: Used to test and calibrate the lamp before normal operation.
- **Output**: Controls the **PWM output** to set the lamp's **color and effect**.

This FB is specifically designed for the **Schneider Harmony XVUC29P** lamp, ensuring proper operation through **PWM-based control**.

### Precautions for Correct Use
- Ensure that the **XVU configuration** is correctly set in the **FlashLamp object** before applying this function block.
- The **Output** signal should be connected to a **PWM-compatible output** for proper effect and color control.
- Use **Commissioning mode** to verify lamp activation before full integration.

***

## FL_Config_BNI_3stacks
This function block configures a **Balluff BNI IOL-8xx** flash lamp. The **color and effect** are controlled through **IO-Link data**.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFL_Up:2
    MyFL_Middle:2
    MyFL_Low:2
    Enable:1 ENO:1
    Commissioning:1 Output:1
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
----------------|--------|-----------------------|-------------------------------------|
| **ENO**        | Output | BOOL                  | Config is enabled                  |
| **MyFL_Up**    | In/Out | OBJ\FLASHLAMP         | Upper segment of flash lamp        |
| **MyFL_Middle**| In/Out | OBJ\FLASHLAMP         | Middle segment of flash lamp       |
| **MyFL_Low**   | In/Out | OBJ\FLASHLAMP         | Lower segment of flash lamp        |
| **Enabled**    | Input  | BOOL                  | Flash lamp is used                 |
| **Commissioning** | Input | BOOL                  | Put object in commissioning         |
| **Output**     | Output | ARRAY[0..1] OF BYTE   | IO-Link structure                  |


### Function
- **Enabled**: Activates the flash lamp.
- **Commissioning**: Used to test and calibrate the lamp before normal operation.
- **Output**: Sends **IO-Link** data to control **color and effect** of the lamp segments.

This FB is specifically designed for **Balluff BNI IOL-8xx** lamps with a **three-stack configuration**.

### Precautions for Correct Use
- Ensure that the **BNI configuration** is correctly set in the **FlashLamp object** before applying this function block.
- The **Output** array should be properly mapped to an **IO-Link compatible device**.
- Each segment (**Upper, Middle, Lower**) must be correctly linked to avoid overlapping controls.
- Use **Commissioning mode** to verify segment activation before full integration.

***

## FlashLamp_Config_Modlight_Nstacks
This function block configures a **Murr MODLIGHT60 Pro** flash lamp with **2 to 5 stack layers**. The **color and effect** are controlled through **data on IO-Link (On 24 bytes)**.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFL_Stack5:2
    MyFL_Stack4:2
    MyFL_Stack3:2
    MyFL_Stack2:2
    MyFL_Stack1:2
    Enable:1 ENO:1
    Invert:1 Data01:1
    Commissioning:1 Data02:1
    space Data03:1
    space Data04:1
    space Data05:1
    space Data06:1
    space Data07:1
    space Data08:1
    space Data09:1
    space Data10:1
    space Data11:1
    space Data12:1
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
----------------|--------|-----------------------|-------------------------------------|
| **ENO**        | Output | BOOL                  | Config is enabled                  |
| **MyFL_Stack5** | In/Out | OBJ\FLASHLAMP         | Object for stack layer 5          |
| **MyFL_Stack4** | In/Out | OBJ\FLASHLAMP         | Object for stack layer 4          |
| **MyFL_Stack3** | In/Out | OBJ\FLASHLAMP         | Object for stack layer 3          |
| **MyFL_Stack2** | In/Out | OBJ\FLASHLAMP         | Object for stack layer 2          |
| **MyFL_Stack1** | In/Out | OBJ\FLASHLAMP         | Object for stack layer 1          |
| **Enable**     | Input  | BOOL                  | Flash lamp is used                 |
| **Invert**     | Input  | BOOL                  | Invert output direction            |
| **Commissioning** | Input | BOOL                  | Put object in commissioning      |
| **Data01**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 1              |
| **Data02**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 2              |
| **Data03**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 3              |
| **Data04**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 4              |
| **Data05**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 5              |
| **Data06**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 6              |
| **Data07**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 7              |
| **Data08**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 8              |
| **Data09**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 9              |
| **Data10**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 10             |
| **Data11**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 11             |
| **Data12**     | Output | ARRAY[0..1] OF BYTE   | IO-Link output data 12             |

### Function
- **Enable**: Activates the flash lamp.
- **Invert**: Inverts the output logic of the stack layers.
- **Commissioning**: Used to test and calibrate the lamp before normal operation.
- **Data01 - Data12**: Sends **IO-Link** data to control **color and effect** of the stack layers.

This FB is specifically designed for **Murr MODLIGHT60 Pro** lamps with a **stackable configuration (2 to 5 layers)**.

### Precautions for Correct Use
- Ensure that the **Modlight configuration** is correctly set in the **FlashLamp object** before applying this function block.
- The **IO-Link data outputs (Data01 - Data12)** must be correctly mapped to the corresponding stack layers.
- Each stack must be properly linked in the configuration to prevent control conflicts.
- Use **Commissioning mode** to verify stack activation before full integration.

***

## FL_Config_Banner_ProIndicator

This function block configures a **Banner Pro Indicator** flash lamp. The color and effect are controlled through **IO-Link data**.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFL:2
    IOL_Output_Data01:2
    IOL_Output_Data02:2
    Enable:1 ENO:1
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|------|--------|-----------|---------|
| **ENO** | Output | BOOL | Config is enabled |
| **MyFL** | In/Out | OBJ\FLASHLAMP\BASE | Flash lamp object |
| **IOL_Output_Data01** | In/Out | ARRAY[0..1] OF BYTE | Datas output WORD 1 |
| **IOL_Output_Data02** | In/Out | ARRAY[0..1] OF BYTE | Datas output WORD 2 |
| **Enable** | Input | BOOL | Use the flash lamp |
| **Commissioning** | Input | BOOL | Put object in commissioning |

### Function

- **Enable** enables the flash lamp object.
- **Commissioning** puts the object in commissioning mode.
- **IOL_Output_Data01** and **IOL_Output_Data02** contain the IO-Link command data generated from the flash lamp color and effect commands.

### Precautions for Correct Use

- Map **IOL_Output_Data01** and **IOL_Output_Data02** to the corresponding Banner Pro Indicator IO-Link output data.

***

## FL_Config_Virtual

This function block configures a **virtual flash lamp** used to apply common effects to multiple flash lamps through **FL_Link**, while allowing individual effects to be applied directly to each lamp.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFL:2
    Enable:1 ENO:1
    Commissioning:1 space
end
```

### Variables

| Name | In/Out | Data Type | Comment |
|------|--------|-----------|---------|
| **ENO** | Output | BOOL | Config is enabled |
| **MyFL** | In/Out | OBJ\FLASHLAMP\BASE | Flash lamp object |
| **Enable** | Input | BOOL | Use the flash lamp |
| **Commissioning** | Input | BOOL | Put object in commissioning |

### Function

- Apply common effects to the virtual flash lamp.
- Use **FL_Link** to distribute the virtual lamp command to physical flash lamps.
- Individual effects can still be applied directly to a physical flash lamp and are handled by the existing rank priority system.

### Precautions for Correct Use

- Use **FL_Link** between the virtual flash lamp and each physical flash lamp that must receive the common command.

***

## FL_Link
This function block links a **Master** flash lamp to a **Slave** flash lamp, ensuring that the **Slave** replicates the effect of the **Master** while maintaining priority control.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyMaster:2
    MySlave:2
    Enable:1 ENO:1
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
----------------|--------|-----------------------|-------------------------------------|
| **ENO**     | Output | BOOL           | Link is enabled                          |
| **MyMaster** | In/Out | OBJ\FLASHLAMP | Check the command of this flash lamp     |
| **MySlave**  | In/Out | OBJ\FLASHLAMP | And write to this slave flash lamp       |
| **Enable**  | Input  | BOOL           | Enable the link                          |

### Function
- **Enable**: Activates the link between the Master and Slave flash lamps.
- **MyMaster**: Reads the effect and priority from the Master flash lamp.
- **MySlave**: Applies the effect and priority to the Slave flash lamp.

This FB ensures that the **Slave** flash lamp mirrors the state of the **Master**, preventing conflicts and maintaining effect priority.

### Precautions for Correct Use
- Ensure that the **Master flash lamp** is properly configured before enabling the link.
- The **Slave** flash lamp should not be controlled by another function block while linked to the Master.
- If multiple FL_Link instances are used, verify that they do not create conflicting links.
- Always test the **linking behavior** in commissioning mode before deployment.

***

## FL_Apply
This function block applies a **color and effect** to a flash lamp while managing **priority levels**. If multiple effects are applied to the same lamp, the one with the **lowest rank value** will be displayed.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFlashLamp:2
    Active:1 ENO:1
    Rank:1 space
    Color:1 space
    Effect:1 space
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
----------------|--------|-----------------------|-------------------------------------|
| **ENO**     | Output | BOOL           | Effect is displayed                             |
| **MyFlashLamp** | In/Out | OBJ\FLASHLAMP | FL object                                       |
| **Active**  | Input  | BOOL           | Activate this effect                            |
| **Rank**    | Input  | USINT          | Priority of this effect (Lower is greater) [1..125] |
| **Color**   | Input  | OBJ\eColor     | Color command of flash lamp                     |
| **Effect**  | Input  | OBJ\eEffect    | Effect of flash lamp                            |


### Function
- **Active**: Enables the specified effect on the flash lamp.
- **Rank**: Determines priority; the effect with the lowest rank takes precedence.
- **Color**: Defines the color of the flash lamp.
- **Effect**: Specifies the lighting effect (steady, flashing, rotating, etc.).
- **ENO**: Confirms that the effect is applied based on priority rules.

This FB ensures that only the **highest priority effect** is displayed when multiple effects are active.

### Precautions for Correct Use
- Ensure that multiple **FL_Apply** instances do not have the same **Rank** on the same lamp to avoid conflicts.
- **Rank values** should be within the range **1 to 125**, with **lower values having higher priority**.
- If an effect is no longer needed, **disable the Active input** to free up priority for other effects.
- Always test effect priority and transitions in commissioning mode before full operation.


***

## FL_ColorEffect (e.g., FL_RedSteady, FL_RedFlashing, FL_RedBlinking, FL_RedRotating, FL_BlueSteady, etc.)
This group of function blocks provides **predefined color and effect combinations** for flash lamps. These blocks simplify implementation by avoiding manual configuration of color and effect.


```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFlashLamp:2
    Active:1 ENO:1
    Rank:1 space
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|-------------|--------|----------------|--------------------------------------------------|
| **ENO**     | Output | BOOL           | Effect is displayed                             |
| **MyFlashLamp** | In/Out | OBJ\FLASHLAMP | FL object                                       |
| **Active**  | Input  | BOOL           | Activate this effect                            |
| **Rank**    | Input  | USINT          | Priority of this effect (Lower is greater)      |

### Function
- **Active**: Enables the effect on the flash lamp.
- **Rank**: Determines priority; the effect with the lowest rank takes precedence.
- **ENO**: Confirms that the effect is applied based on priority rules.
- The color and effect are predefined in the function block name, e.g.:
  - **FL_RedSteady** → Red light, steady effect.
  - **FL_BlueFlashing** → Blue light, flashing effect.

This FB ensures a **quick and standardized application** of common light effects.

### Precautions for Correct Use
- Ensure that multiple **FL_ColorEffect** instances do not have the same **Rank** on the same lamp to avoid conflicts.
- **Rank values** should be within the range **1 to 125**, with **lower values having higher priority**.
- These blocks are designed for quick deployment—if customization is needed, use **FL_Apply** instead.
- Always test effect priority and transitions in commissioning mode before full operation.


***

## FL_Level
This function block displays a **progressive filling effect** on a **multi-stack flash lamp**, allowing for a **level-based visualization**.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyFL_Stack1:2
    MyFL_Stack2:2
    Active:1 ENO:1
    Rank:1 space
    Progress:1 space
    ColorFilling:1 space
    ColorEmpty:1 space
end
```

### Variables
| **Name**    | **In/Out** | **Data Type** | **Comment**                          |
|-------------|--------|----------------|--------------------------------------------------|
| **ENO**        | Output | BOOL           | Effect is displayed                             |
| **MyFL_Stack1** | In/Out | OBJ\FLASHLAMP | Object for stack layer 1                        |
| **MyFL_Stack2** | In/Out | OBJ\FLASHLAMP | Object for stack layer 2                        |
| **Active**     | Input  | BOOL           | Activate this effect                            |
| **Rank**       | Input  | USINT          | Priority of this effect (Lower is greater)      |
| **Progress**   | Input  | REAL           | Define level in filling mode [0..100%]         |
| **ColorFilling** | Input | OBJ\eColor    | Color of filled part                           |
| **ColorEmpty** | Input | OBJ\eColor     | Color of empty part                            |

### Function
- **Active**: Enables the filling effect.
- **Rank**: Determines priority; the effect with the lowest rank takes precedence.
- **Progress**: Defines the percentage of the stacks that should be **filled**.
- **ColorFilling**: Sets the color of the **filled** part.
- **ColorEmpty**: Sets the color of the **empty** part.
- **ENO**: Confirms that the effect is applied based on priority rules.

This FB allows for **real-time visualization** of progress levels using stacked flash lamps.

### Precautions for Correct Use
- Ensure that multiple **FL_Level** instances do not have the same **Rank** on the same lamp to avoid conflicts.
- **Rank values** should be within the range **1 to 125**, with **lower values having higher priority**.
- If the **Progress** is **0%**, all stacks will be in **ColorEmpty**; if **100%**, all will be in **ColorFilling**.
- Always test effect priority and transitions in commissioning mode before full operation.

> [!WARNING]  
> The **FL_Level** function only works with **FlashLamp_Config_Modlight**.
> - Ensure that it is applied to the **first stack** of the module.
> - If the level effect has a **higher priority**, it will be activated and will **disable all other stacks**.
> - Lower priority effects on different stacks will be overridden when a higher priority level effect is active.
> - **Both MyFL_Stack1 and MyFL_Stack2 must be properly configured** for correct operation.

***

# Sample Programming

A virtual flash lamp can be used as a common command source and linked to several physical flash lamps:

![Virtual configuration](https://github.com/Folders/Omron_Library_FB/blob/Prototype/Documents/images/flashlamp/virtual_config.png)

Effects applied to the virtual flash lamp are distributed to the linked lamps, while a specific lamp can still receive its own effect:

![Virtual effect application](https://github.com/Folders/Omron_Library_FB/blob/Prototype/Documents/images/flashlamp/virtual_apply.png)

An example of a flash lamp configuration, with the choice of the number of elements. There is also a link between stack 3 and 4:
![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/flashlamp/config.png)

Here is an example of effect application:
![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/flashlamp/apply.png)

And an example of level application:
![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/flashlamp/level.png)
