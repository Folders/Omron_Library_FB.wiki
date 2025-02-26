# Bloc Diagram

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
```

# Test visu FB
```mermaid
%%{init: {"theme": "forest"}}%%

block-beta
block
    columns 2
    myDB:2
    Enabled:1
    ENO:1
    Name:1
    ErrorID:1
    aaa:1 space
    bbb:1 space
    space ccc:1
end
```

| Name                 | Direction | Type            | Edge Detection | Default Value | Initial State | Description                                    |
|----------------------|-----------|-----------------|----------------|---------------|--------------|------------------------------------------------|
| ENO                 | Output    | BOOL            | No Edge        | False         | False        | Indicates the output enable signal             |
| My_Pneumatic        | In/Out    | OBJ\PNEUMATIC   | No Edge        | False         | False        | Represents the pneumatic object                |
| Activate            | Input     | BOOL            | No Edge        | False         | False        | Activates the cylinder                         |
| Enabled             | Input     | BOOL            | No Edge        | False         | False        | Checks if the cylinder is mounted on the machine |
| Error               | Output    | BOOL            | No Edge        | False         | False        | Indicates a misconfiguration or misuse         |
| TimeMax             | Input     | TIME            | No Edge        | T#0S          | False        | False        | Maximum allowed moving time                   |
| Cmd_Out             | In/Out    | BOOL            | No Edge        | False         | False        | Command to move the cylinder to the OUT position |
| Cpt_Out_Mounted     | Input     | BOOL            | No Edge        | False         | False        | Indicates if the OUT position sensor is mounted |
| Cpt_Out             | Input     | BOOL            | No Edge        | False         | False        | Signal from the OUT position sensor            |
| Time_Out            | Input     | TIME            | No Edge        | False         | False        | Time to move to the OUT position without sensor |
| Cmd_In              | In/Out    | BOOL            | No Edge        | False         | False        | Command to move the cylinder to the IN position |
| Cpt_In_Mounted      | Input     | BOOL            | No Edge        | False         | False        | Indicates if the IN position sensor is mounted  |
| Cpt_In              | Input     | BOOL            | No Edge        | False         | False        | Signal from the IN position sensor             |
| Time_In             | Input     | TIME            | No Edge        | False         | False        | Time to move to the IN position without sensor  |
| Commissioning       | Input     | BOOL            | No Edge        | False         | False        | Puts the cylinder in commissioning mode         |


```bash
Project/
├── src/
│   ├── main/
│   │   ├── App.java
│   │   ├── Utils.java
│   │   └── config/
│   │       └── settings.json
│   ├── test/
│   │   └── AppTest.java
├── README.md
├── .gitignore
└── pom.xml
```

Note : 
> [!NOTE]
> I want the readers to read it carefully as it contains many important docs.

Tips : 
> [!TIP]
> Use the command line to detect and resolve the errors!

Warning :
> [!WARNING]
> DON'T DELETE THE `package.json` file!

Caution : 
> [!CAUTION]
> Don't execute the code without commenting the test cases.

Important : 
> [!IMPORTANT]  
> Read the contribution guideline before adding a pull request.


# Color test
<span style="color:blue">some *This is Blue italic.* text</span>

$${\color{red}Rouge}$$
${\color{green}Vert}$
{\color{yellow}Jaune}


${\color{navy}Navy}$

🔴 red: +5V
🟠 orange: +3.3V
⚫ black: ground
⚪ white: ground (pull-down)
🟣 purple: I2C signal
🟢 green: clock signal
🟡 yellow: WS2812 signal
🔵 blue: resistor bridge (analogue) input