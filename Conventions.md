# Variables Convention

This document outlines the naming conventions used for variables, function blocks (FB), and constants in the Sysmac Studio library. Consistent naming ensures clarity, readability, and ease of maintenance.

## General Rules

- **PascalCase** is used for Function Block I/O and Function Block names.
- **camelCase** is used for internal variables.
- **Screaming_Snake_Case** is used for constants.
### Function Block I/O Naming

Function block I/O variables follow the **PascalCase** convention.

Variables that require hardware or network mapping shall use a dedicated prefix. The prefix identifies the source of the mapped data, making hardware interfaces immediately recognizable within the function block.

Only mapped variables shall use these prefixes. Logical variables, commands, configuration parameters, and status variables shall not use any prefix.

| Prefix | Source | Example |
|--------|--------|---------|
| `IO_` | Local PLC I/O | Digital or analog signals mapped to the local PLC I/O. |
| `SF_` | Safety I/O | Variables mapped from the Safety CPU or Safety I/O. |
| `EC_` | EtherCAT | Variables mapped from an EtherCAT slave device. |
| `EIP_` | EtherNet/IP | Variables exchanged through an EtherNet/IP connection. |
| `IOL_` | IO-Link | Process data mapped from an IO-Link device. |

Examples of standard variables:

- `Enable`
- `VelocityRef`
- `Reset`

Examples of mapped variables:

- `IO_StartButton`
- `IO_Pressure`
- `S_EStop`
- `EC_StatusWord`
- `EIP_RunCommand`
- `IOL_ProcessData`

### Internal Variable Naming

- Internal variables should follow the camelCase convention to distinguish them from I/O variables.
- Example:
  - `currentTemperature`
  - `motorControlFlag`

### Function Block Naming

- Function blocks are named using PascalCase with underscores (`_`) to separate parts of the name. This format improves auto-completion and readability.
- The structure of the name is:
  - **Object_Function_Description**
- Example:
  - `Pneu_Config_SimpleActing`
  - `Pneu_GoOut`

### Constant Naming

- Constants should use Screaming_Snake_Case for clear differentiation from other variables.
- Example:
  - `MAX_TEMPERATURE`
  - `DEFAULT_TIMEOUT`

## Summary Table

| Element            | Convention             | Example                      |
| ------------------ | ---------------------- | ---------------------------- |
| FB I/O Variables   | PascalCase             | `FlowRate`, `ValvePosition`  |
| Internal Variables | camelCase              | `currentFlow`, `isValveOpen` |
| FB Names           | PascalCase with `_`    | `Sensor_Read_Temperature`    |
| Constants          | Screaming_Snake_Case   | `MAX_PRESSURE`, `ERROR_CODE` |

By adhering to these conventions, you ensure uniformity and improve collaboration within the development team.

# Structures Convention

Structures in Sysmac Studio should be organized to ensure clarity and align with specific functional purposes. The parent objects are written in uppercase to distinguish them from child structures. Additionally, child structures begin with the parent object name in lowercase, followed by the full name in PascalCase. In the parent structure, these child names are abbreviated for simplicity.

## Explanation of Base Children

- **Cmd**: Represents commands given to the object.
- **Cfg**: Contains the configuration of the object, generally static.
- **Sta**: Reflects the current status of the object, including feedback.
- **Msg**: Includes alarms related to the object.
- **Xch**: Contains variables for inter-block commands, distinct from user or IAG-generated commands. Must be not used by user !

## Example of Structure Organization

| Structure Name     | Field Name       | Data Type              | Comment                                                                    |
| ------------------ | ---------------- | ---------------------- | -------------------------------------------------------------------------- |
| PNEUMATIC          | Cfg              | OBJ/Pneumatic_Config   | Configuration                                                              |
|                    | Cmd              | OBJ/Pneumatic_Command  | Command                                                                    |
|                    | Sta              | OBJ/Pneumatic_Status   | Status                                                                     |
|                    | Msg              | OBJ/Pneumatic_Message  | Alarms                                                                     |
|                    | Xch              | OBJ/Pneumatic_Exchange | Private                                                                    |
| Pneumatic_Command  | GoOut            | BOOL                   | "Flank" order to go OUT                                                    |
|                    | GoIn             | BOOL                   | "Flank" order to go IN                                                     |
|                    | ...              | ...                    | ...                                                                        |
| Pneumatic_Config   | AsSensorOut      | BOOL                   | Cylinder is equipped with OUT position sensor                              |
|                    | AsSensorIn       | BOOL                   | Cylinder is equipped with IN position sensor                               |
|                    | ...              | ...                    | ...                                                                        |
| Pneumatic_Status   | IsOut            | BOOL                   | Cylinder is OUT                                                            |
|                    | IsIn             | BOOL                   | Cylinder is IN                                                             |
|                    | ...              | ...                    | ...                                                                        |
| Pneumatic_Message  | MultiOrder       | BOOL                   | Cylinder receives "Flank" and "Coil" orders                                |
|                    | TooMuchTimeToOut | BOOL                   | Cylinder took too much time to go to OUT position                          |
|                    | TooMuchTimeToIn  | BOOL                   | Cylinder took too much time to go to IN position                           |

> [!NOTE]
> The parent objects are written in uppercase to distinguish them from child structures.

Proper structuring ensures that each functional area is explicitly defined and easy to maintain.
