# Description of Object

The **State** object implements a **state machine based on the PackML model**, adapted for PLC programming.  
It manages machine states, transitions, and commands in a standardized and deterministic way.

![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/state/packML.png)

The state machine is composed of three main categories of states:

| Type | Color | Description |
|-----|-----|-----|
| Wait States | Yellow | Stable states where the machine remains until a command is received. |
| Acting States | Green | Transitional states where the machine performs actions before reaching the next state. |
| Mixed State | Blue | `Execute` is both stable and active because the machine continues running while waiting for commands. |

### Wait States (Yellow)

These states represent **stable operating conditions** of the machine.

Examples:
- `Stopped`
- `Idle`
- `Held`
- `Suspended`
- `Completed`
- `Aborted`

The machine **remains in these states until a command is received**.
Commands (shown in **turquoise** in the diagram) are written into the `State_Command` structure and allow the machine to **leave a wait state**.
Example transitions:
- `Start` : `Idle → Starting`
- `Stop` : `Execute → Stopping`
- `Abort` : Any state → `Aborting`

### Acting States (Green)
These states represent **transitional operations** performed by the machine.
Examples:
- `Starting`
- `Stopping`
- `Resetting`
- `Holding`
- `Completing`

While the machine is in an acting state, the PLC logic performs the necessary actions (movement, stopping axes, clearing faults, etc.).
To leave these states, the **`State_CmdSC` function block** must be triggered.  
This block sends the **State Complete (SC)** signal which moves the machine to the next wait state.

Example:
- `Starting → Execute`
- `Stopping → Stopped`

### Mixed State (Blue)
`Execute` is a **mixed state**.
The machine is actively running while also waiting for commands.  
From this state, multiple commands can be issued:
- `Hold`
- `Suspend`
- `Complete`
- `Stop`
- `Abort`

### Commands and Transitions
Commands are written to the **`State_Command` structure**.
They allow the machine to **leave wait states and enter the corresponding acting state**.
Acting states are then completed using the **`State_CmdSC` function block**, which performs the transition to the next stable state.

This separation ensures:
- Clear distinction between **operator commands** and **machine actions**
- Deterministic transitions
- Easy debugging and traceability in PLC diagnostics.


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
%%{
    init: {
        'theme':'neutral',
        'class': {
          'hideEmptyMembersBox': 'true'
        }
    }
}%%

classDiagram

namespace Master {

    class State_Config.A {
        State_Config: ⇆ MyState(STATE)
        State_Config: ⇥ bool Use_Aborting
        State_Config: ⇥ bool Use_Clearing
        State_Config: ⇥ bool Use_Resetting
        State_Config: ⇥ bool Use_Starting
        State_Config: ⇥ bool Use_Stopping
        State_Config: ⇥ bool Use_Held
        State_Config: ⇥ bool Use_Holding
        State_Config: ⇥ bool Use_UnHolding
        State_Config: ⇥ bool Use_Suspended
        State_Config: ⇥ bool Use_Suspending
        State_Config: ⇥ bool Use_UnSuspending
        State_Config: ⇥ bool Use_Completing
        State_Config: ⇥ bool Use_Completed
        State_Config: ⇥ bool DisableSuspendToHeld
    }

    class State_CS.A {
        State_CS: ⇆ MyState(STATE)
        State_CS: ⇥ bool StateComplete
        State_CS: ↦ bool ENO
    }

    class State_Abort.A {
        State_Abort: ⇆ MyState(STATE)
        State_Abort: ⇥ bool EN
    }

    class State_Clear.A {
        State_Clear: ⇆ MyState(STATE)
        State_Clear: ⇥ bool EN
    }

    class State_XXX.A {
        State_XXX: ⇆ MyState(STATE)
        State_XXX: ⇥ bool EN
    }

    class STATE.A {
    }
    
}


namespace Slave {

    class State_Summarize{
        State_Summarize: ⇆ MySlave(STATE)
        State_Summarize: ⇆ MyMaster(STATE)
        State_Summarize: ⇥ bool Enable
        State_Summarize: ⇥ bool NotUseMaster_Abort
        State_Summarize: ⇥ bool NotUseMaster_Clear
        State_Summarize: ⇥ bool NotUseMaster_Reset
        State_Summarize: ⇥ bool NotUseMaster_Start
        State_Summarize: ⇥ bool NotUseMaster_Stop
        State_Summarize: ⇥ bool NotUseMaster_Hold
        State_Summarize: ⇥ bool NotUseMaster_UnHold
        State_Summarize: ⇥ bool NotUseMaster_Suspend
        State_Summarize: ⇥ bool NotUseMaster_Unsuspend
        State_Summarize: ⇥ bool NotUseMaster_Complete
        State_Summarize: ⇥ bool Interlock_Aborting
        State_Summarize: ⇥ bool Interlock_Clear
        State_Summarize: ⇥ bool Interlock_Reset
        State_Summarize: ⇥ bool Interlock_Start
        State_Summarize: ⇥ bool Interlock_Stop
        State_Summarize: ⇥ bool Interlock_Hold
        State_Summarize: ⇥ bool Interlock_UnHold
        State_Summarize: ⇥ bool Interlock_Suspend
        State_Summarize: ⇥ bool Interlock_Unsuspend
        State_Summarize: ⇥ bool Interlock_Complete
    }

    class State_Config.B {
        State_Config: ⇆ MyState(STATE)
        State_Config: ⇥ bool Use_Aborting
        State_Config: ⇥ bool Use_Clearing
        State_Config: ⇥ bool Use_Resetting
        State_Config: ⇥ bool Use_Starting
        State_Config: ⇥ bool Use_Stopping
        State_Config: ⇥ bool Use_Held
        State_Config: ⇥ bool Use_Holding
        State_Config: ⇥ bool Use_UnHolding
        State_Config: ⇥ bool Use_Suspended
        State_Config: ⇥ bool Use_Suspending
        State_Config: ⇥ bool Use_UnSuspending
        State_Config: ⇥ bool Use_Completing
        State_Config: ⇥ bool Use_Completed
        State_Config: ⇥ bool DisableSuspendToHeld
    }

    class State_CS.B {
        State_CS: ⇆ MyState(STATE)
        State_CS: ⇥ bool StateComplete
        State_CS: ↦ bool ENO
    }

    class State_Abort.B {
        State_Abort: ⇆ MyState(STATE)
        State_Abort: ⇥ bool EN
    }

    class State_Clear.B {
        State_Clear: ⇆ MyState(STATE)
        State_Clear: ⇥ bool EN
    }

    class State_XXX.B {
        State_XXX: ⇆ MyState(STATE)
        State_XXX: ⇥ bool EN
    }

    class STATE.B {
    }
    
}


class eState{
<<enumeration>>
0: NotStarted
1: Aborting
2: Aborted
3: Clearing
4: Stopping
5: Stopped
6: Resetting
7: Idle
8: Starting
9: Execute
10: Holding
11: Held
12: Unholding
13: Suspending
14: Suspended
15: Unsuspending
16: Completing
17: Completed
20: ErrorState
}


State_Config.A <--> STATE.A
State_CS.A --> STATE.A
STATE.A <-- State_Abort.A
STATE.A <-- State_Clear.A
STATE.A <-- State_XXX.A

State_Config.A <--> State_Summarize
State_Summarize <--> State_Config.B 
State_Config.B <--> STATE.B
State_CS.B --> STATE.B
STATE.B <-- State_Abort.B
STATE.B <-- State_Clear.B
STATE.B <-- State_XXX.B

```

## Structure
General structure
``` 
STATE
├── Cfg
│    ├── Used_Aborting (BOOL)               - State "Aborting" is used
│    ├── Used_Clearing (BOOL)               - State "Clearing" is used
│    ├── Used_Stopping (BOOL)               - State "Stopping" is used
│    ├── Used_Resetting (BOOL)              - State "Resetting" is used
│    ├── Used_Starting (BOOL)               - State "Starting" is used
│    ├── Used_Holding (BOOL)                - State "Holding" is used
│    ├── Used_Held (BOOL)                   - State "Held" is used
│    ├── Used_UnHolding (BOOL)              - State "UnHolding" is used
│    ├── Used_Suspending (BOOL)             - State "Suspending" is used
│    ├── Used_Suspended (BOOL)              - State "Suspended" is used
│    ├── Used_UnSuspending (BOOL)           - State "UnSuspended" is used
│    ├── Used_Completing (BOOL)             - State "Completing" is used
│    ├── Used_Completed (BOOL)              - State "Completed" is used
│    ├── Opt_SuspendToHeld (BOOL)           - State can move from "Suspend" to "Held"
│    └── IsSlave (BOOL)                     - Machine state is a slave
├── Xch
│    ├── Abort (BOOL)                       - Order to change state to Aborted
│    ├── Clear (BOOL)                       - Order to change state from Aborted to Stopped
│    ├── Reset (BOOL)                       - Order to change state from Stopped to IDLE
│    ├── Start (BOOL)                       - Order to change state from IDLE to Execute
│    ├── Stop (BOOL)                        - Order to change state to Stopped
│    ├── Hold (BOOL)                        - Order to change state from Execute to Held
│    ├── UnHold (BOOL)                      - Order to change state from Held to Execute
│    ├── Suspend (BOOL)                     - Order to change state from Execute to Suspended
│    ├── UnSuspend (BOOL)                   - Order to change state from Suspended to Execute
│    ├── Complete (BOOL)                    - Order to change state from Execute to Completed
│    ├── SC (BOOL)                          - State complete order
│    └── SC_From (OBJ\eState)               - Change of which states
├── XchSlave
│    └── (OBJ\State_Exchange)               - Commands received when object is slave, same as Cmd
├── Sta
│    ├── Work (BOOL)                        - After Abort
│    ├── Ready (BOOL)                       - After Stop
│    ├── Run (BOOL)                         - After Idle
│    ├── InWait (BOOL)                      - In a waiting state
│    └── InActing (BOOL)                    - In an acting state
├── Lock
│    ├── Aborting (BOOL)                    - Lock master "Aborting" state
│    ├── Clearing (BOOL)                    - Lock master "Clearing" state
│    ├── Stopping (BOOL)                    - Lock master "Stopping" state
│    ├── Resetting (BOOL)                   - Lock master "Resetting" state
│    ├── Starting (BOOL)                    - Lock master "Starting" state
│    ├── Holding (BOOL)                     - Lock master "Holding" state
│    ├── UnHolding (BOOL)                   - Lock master "UnHolding" state
│    ├── Suspending (BOOL)                  - Lock master "Suspending" state
│    ├── UnSuspending (BOOL)                - Lock master "UnSuspending" state
│    └── Completing (BOOL)                  - Lock master "Completing" state
├── Value (OBJ\eState)                      - Current state value
├── IsAborting (BOOL)                       - Acting state between "Work" → ABORTED
├── IsAborted (BOOL)                        - Acting state ABORTED
├── IsClearing (BOOL)                       - Acting state between ABORTED → STOPPED
├── IsStopping (BOOL)                       - Acting state between "Ready" → STOPPED
├── IsStopped (BOOL)                        - Waiting state STOPPED
├── IsResetting (BOOL)                      - Acting state between STOPPED → IDLE
├── IsIdle (BOOL)                           - Waiting state IDLE
├── IsStarting (BOOL)                       - Acting state between IDLE → EXECUTE
├── IsExecute (BOOL)                        - Acting state EXECUTE
├── IsHolding (BOOL)                        - Acting state between EXECUTE → HELD
├── IsHeld (BOOL)                           - Acting state HELD
├── IsUnHolding (BOOL)                      - Acting state between HELD → EXECUTE
├── IsSuspending (BOOL)                     - Acting state between EXECUTE → SUSPENDED
├── IsSuspended (BOOL)                      - Waiting state SUSPENDED
├── IsUnSuspending (BOOL)                   - Acting state between SUSPENDED → EXECUTE
├── IsCompleting (BOOL)                     - Acting state between EXECUTE → COMPLETED
└── IsCompleted (BOOL)                      - Acting state COMPLETE
```

## Enum

> [!WARNING]
> The enumeration **`eState`** does **not follow the standard PackML numeric order**.

The values were intentionally reorganized to provide a **more logical progression of states** and **simpler numeric values for debugging, traces, and logs** inside the PLC.  
This makes state transitions easier to read when monitoring variables or analyzing execution traces.

| Name | Value | Description |
|-----|-----|-----|
| NotStarted | 0 | Initial state when the state machine has not yet been initialized. |
| Aborting | 1 | Transition state triggered by an Abort command or machine fault. |
| Aborted | 2 | Machine is in an aborted condition and waiting for a Clear command. |
| Clearing | 3 | Faults are being cleared before returning to the Stopped state. |
| Stopping | 4 | Controlled stop procedure is executed. |
| Stopped | 5 | Machine is powered and stationary. Communication with other systems remains active. |
| Resetting | 6 | Machine prepares the system after a Reset command before entering Idle. |
| Idle | 7 | Machine is ready to start but not yet executing production. |
| Starting | 8 | Machine is executing startup procedures before entering Execute. |
| Execute | 9 | Machine is performing its normal production operation. |
| Holding | 10 | Controlled transition from Execute to Held state. |
| Held | 11 | Machine operation is temporarily paused by operator or control logic. |
| Unholding | 12 | Transition state returning from Held to Execute. |
| Suspending | 13 | Controlled transition from Execute to Suspended state. |
| Suspended | 14 | Machine is running but not producing product. |
| Unsuspending | 15 | Transition state returning from Suspended to Execute. |
| Completing | 16 | Controlled stop initiated from Execute after production cycle. |
| Completed | 17 | Production cycle finished. Waiting for Stop command. |
| ErrorState | 20 | Machine state indicating an internal error in the state system. |

***

# Function and Function Blocks (FB)

| Function Block | Description |
|---------------|-------------|
| State_Config | Configures the state machine behavior and enabled states. |
| State_SC | Validates the completion of an acting state and performs the transition to the next state. |
| State_Abort | Sends an "Abort" command to the state machine. |
| State_Clear | Sends a "Clear" command to exit the Aborted state. |
| State_Reset | Sends a "Reset" command to move from Stopped to Idle. |
| State_Start | Sends a "Start" command to begin machine execution. |
| State_Stop | Sends a "Stop" command to bring the machine to the Stopped state. |
| State_Hold | Sends a "Hold" command to temporarily pause machine execution. |
| State_UnHold | Sends an "UnHold" command to resume execution from Held state. |
| State_Suspend | Sends a "Suspend" command to pause production while keeping the machine ready. |
| State_UnSuspend | Sends an "UnSuspend" command to return from Suspended to Execute state. |
| State_Complete | Sends a "Complete" command to finish the production cycle. |
| State_Summarize | Links a master state machine with slave machines and summarizes their states. |

***

## State_Config
Configures the **STATE** object and defines which PackML-inspired states are used by the machine.

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyState:2
    Enable:1 ENO:1
    Use_Aborting:1 space
    Use_Clearing:1 space
    Use_Resetting:1 space
    Use_Starting:1 space
    Use_Stopping:1 space
    Use_Held:1 space
    Use_Holding:1 space
    Use_UnHolding:1 space
    Use_Suspended:1 space
    Use_Suspending:1 space
    Use_UnSuspending:1 space
    Use_Completing:1 space
    Use_Completed:1 space
    DisableSuspendToHeld:1 space
end
```

### Variables
| Name | In/Out | Data Type | Inital Value | Comment |
|------|--------|-----------|--------------|---------|
| ENO | Output | BOOL | FALSE | Enabled |
| MyState | In/Out | OBJ\STATE | - | State object |
| Enable | Input | BOOL | FALSE | Enabled status machine |
| Use_Aborting | Input | BOOL | FALSE | Use "Aborting" state |
| Use_Clearing | Input | BOOL | FALSE | Use "Clearing" state |
| Use_Resetting | Input | BOOL | FALSE | Use "Resetting" state |
| Use_Starting | Input | BOOL | FALSE | Use "Starting" state |
| Use_Stopping | Input | BOOL | FALSE | Use "Stopping" state |
| Use_Held | Input | BOOL | FALSE | Use "Held" state |
| Use_Holding | Input | BOOL | FALSE | Use "Holding" state |
| Use_UnHolding | Input | BOOL | FALSE | Use "UnHolding" state |
| Use_Suspended | Input | BOOL | FALSE | Use "Suspended" state |
| Use_Suspending | Input | BOOL | FALSE | Use "Suspending" state |
| Use_UnSuspending | Input | BOOL | FALSE | Use "UnSuspending" state |
| Use_Completed | Input | BOOL | FALSE | Use "Completed" state |
| Use_Completing | Input | BOOL | FALSE | Use "Completing" state |
| DisableSuspendToHeld | Input | BOOL | FALSE | Disable the change from "Suspend" to "Held" |

### Function
This function block configures the **STATE** object and defines the behavior of the state machine.

- If `Enable` is set to `TRUE`, the state machine is enabled.
- The selected `Use_...` inputs define which optional states are active in the machine.
- Disabled states are ignored by the state management.
- `DisableSuspendToHeld` prevents the transition from **Suspended** to **Held**.
- The configuration is written into `MyState.Cfg`.

This block must be called to initialize the object before using state commands such as **Start**, **Stop**, **Reset**, or **Abort**.

### Precautions for Correct Use
- Use only **one** `State_Config` block per `MyState` object.
- Call this block cyclically with the same `MyState` instance.
- Enable only the states required by the application.
- Check that the selected states are consistent with the machine sequence.
- Configure the object before using any command FB on the same `MyState`.

***

## State_SC

Completes an **acting state** and performs the transition to the next
wait state.

``` mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    State:2
    StateComplete:1 ENO:1
end
```

### Variables

| Name | In/Out | Data Type | Inital Value | Comment |
|------|--------|-----------|--------------|---------|
| ENO | Output | BOOL | FALSE | Enabled |
| MyState | In/Out | OBJ\STATE | - | State object |
| StateComplete| Input | BOOL | FALSE | Acting state is finished |


### Function

This function block is used to **exit an acting state** once the
associated machine action is finished.

-   When the machine enters an **acting state** (for example `Starting`,
    `Stopping`, `Holding`, etc.), the PLC program executes the required
    actions.
-   When these actions are completed, `StateComplete` must be set to
    `TRUE`.
-   The block then sends the **SC (State Complete)** command to the
    state machine.
-   The machine transitions from the acting state to the corresponding
    **wait state**.

Examples of transitions: - `Starting → Execute` - `Stopping → Stopped` -
`Holding → Held` - `Completing → Completed`

This block ensures that **state transitions occur only when the machine
action has been completed**.

### Precautions for Correct Use

-   Call this block **only during acting states**.
-   Trigger `StateComplete` **once the physical or logical action is
    finished**.
-   Do not activate `StateComplete` continuously; it should represent
    the completion of the action.
-   Use a single `State_SC` block per `STATE` object.

***

## State_xxx

Sends a **state command** to the `STATE` object.

``` mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyState:2
    EN:1 space
end
```

### Variables

| Name    | In/Out | Data Type | Inital Value | Comment        |
|---------|--------|-----------|--------------|----------------|
| EN      | Input  | BOOL      | FALSE        | Enable command |
| MyState | In/Out | OBJ       | \-           | State object   |

### Function

This function block sends a **specific command** to the state machine
when `EN` is set to `TRUE`.

- The command depends on the FB used:
  - `State_Abort` sends an **Abort** command
  - `State_Clear` sends a **Clear** command
  - `State_Reset` sends a **Reset** command
  - `State_Start` sends a **Start** command
  - `State_Stop` sends a **Stop** command
  - `State_Hold` sends a **Hold** command
  - `State_UnHold` sends an **UnHold** command
  - `State_Suspend` sends a **Suspend** command
  - `State_UnSuspend` sends an **UnSuspend** command
  - `State_Complete` sends a **Complete** command

The block is used to **leave a wait state** and request the related
transition in the state machine.

### Precautions for Correct Use

- Use the command only when the current state allows the transition.
- Call the FB with the same `MyState` object cyclically.
- Use one FB instance per command request.
- Do not use this block to leave an **acting state**. Use `State_SC` for
  that.

***

## State_Summarize
Links a **slave state machine** to a **master state machine** and propagates commands between them.


> [!WARNING]  
> Only **one level of master/slave relationship is supported**.  
> The system is **not designed for hierarchical chains with three levels or more** (for example: Master → Slave → Sub-Slave).

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
block
    columns 2
    MyMaster:2
    MySlave:2
    Enable:1 ENO:1
    NotUseMaster_Abort:1 space
    NotUseMaster_Clear:1 space
    NotUseMaster_Reset:1 space
    NotUseMaster_Start:1 space
    NotUseMaster_Stop:1 space
    NotUseMaster_Hold:1 space
    NotUseMaster_UnHold:1 space
    NotUseMaster_Suspend:1 space
    NotUseMaster_Unsuspend:1 space
    NotUseMaster_Complete:1 space
    Interlock_Aborting:1 space
    Interlock_Clearing:1 space
    Interlock_Resetting:1 space
    Interlock_Starting:1 space
    Interlock_Stopping:1 space
    Interlock_Holding:1 space
    Interlock_Unholding:1 space
    Interlock_Suspending:1 space
    Interlock_Unsuspending:1 space
    Interlock_Completing:1 space
end
```

### Variables
| Name | In/Out | Data Type | Inital Value | Comment |
|------|--------|-----------|--------------|---------|
| ENO | Output | BOOL | FALSE | Enabled |
| MySlave | In/Out | OBJ\STATE | - | Slave state |
| MyMaster | In/Out | OBJ\STATE | - | Master state, give order to slave state |
| Enable | Input | BOOL | FALSE | Enabled link between master and slave |
| NotUseMaster_Abort | Input | BOOL | FALSE | Not use "Abort" order from master |
| NotUseMaster_Clear | Input | BOOL | FALSE | Not use "Clear" order from master |
| NotUseMaster_Reset | Input | BOOL | FALSE | Not use "Reset" order from master |
| NotUseMaster_Start | Input | BOOL | FALSE | Not use "Start" order from master |
| NotUseMaster_Stop | Input | BOOL | FALSE | Not use "Stop" order from master |
| NotUseMaster_Hold | Input | BOOL | FALSE | Not use "Hold" order from master |
| NotUseMaster_UnHold | Input | BOOL | FALSE | Not use "UnHold" order from master |
| NotUseMaster_Suspend | Input | BOOL | FALSE | Not use "Suspend" order from master |
| NotUseMaster_Unsuspend | Input | BOOL | FALSE | Not use "Unsuspend" order from master |
| NotUseMaster_Complete | Input | BOOL | FALSE | Not use "Complete" order from master |
| Interlock_Aborting | Input | BOOL | FALSE | The master waits until the slave's "Aborting" state is finished |
| Interlock_Clearing | Input | BOOL | FALSE | The master waits until the slave's "Clearing" state is finished |
| Interlock_Resetting | Input | BOOL | FALSE | The master waits until the slave's "Resetting" state is finished |
| Interlock_Starting | Input | BOOL | FALSE | The master waits until the slave's "Starting" state is finished |
| Interlock_Stopping | Input | BOOL | FALSE | The master waits until the slave's "Stopping" state is finished |
| Interlock_Holding | Input | BOOL | FALSE | The master waits until the slave's "Holding" state is finished |
| Interlock_Unholding | Input | BOOL | FALSE | The master waits until the slave's "Unholding" state is finished |
| Interlock_Suspending | Input | BOOL | FALSE | The master waits until the slave's "Suspending" state is finished |
| Interlock_Unsuspending | Input | BOOL | FALSE | The master waits until the slave's "Unsuspending" state is finished |
| Interlock_Completing | Input | BOOL | FALSE | The master waits until the slave's "Completing" state is finished |

### Function
This function block links a **master state machine** to a **slave state machine**.

When enabled:

- Commands from the **master** can be propagated to the **slave**.
- Individual commands can be disabled using the `NotUseMaster_...` inputs.
- This allows filtering which master commands are forwarded to the slave machine.

The block also provides **state interlocking**:

- When an `Interlock_...` input is enabled, the **master will wait** until the slave finishes the corresponding acting state.
- This ensures synchronized behavior between machines.

Typical use cases include:

- Machine modules controlled by a main machine
- Conveyor sections synchronized with a production cell
- Peripheral equipment following the master machine state.

### Precautions for Correct Use
- Use only **one master per slave**.
- Ensure both `MyMaster` and `MySlave` objects are properly configured.
- Avoid circular links between machines.
- Use interlocks only when synchronization is required.

***

# Sample Programming

## Command Section

The state machine configuration block is not placed in the **Config** section like other objects.  
Instead, a dedicated **Command** section is created. This section contains both the **state machine configuration** and **all transition conditions**.

![State configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/state/stateConfig.png)

Placing all this information in a single location provides a **complete overview of the machine behavior and state transitions**.

> **Info**  
> It is recommended to place the **Command** section after the different **Function** sections and before the **Message** section, which handles the machine status information.


## Acting State section

After the Command section, a dedicated rung is created for each **acting state**.  
These rungs follow the naming convention `Cmd_<State>` and each rung contains the **actions that must be executed while the machine is in that state**.

![Acting State](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/state/stateCmd.png)

Organizing the code by machine state improves **readability and maintainability**, making the machine behavior easier to understand during development and troubleshooting.

> **Note**  
> There are several ways to implement **acting states**.  
> The example above illustrates the implementation of a **sequence-based logic**.  
> You can find additional implementation examples in the project, demonstrating different possible patterns.


## IAG

In the **IAG project**, you can find a graphical representation of the state machine.  
This visualization highlights both the **currently active state** and the **state currently in execution**.

This view helps to quickly understand the machine behavior and simplifies **debugging and commissioning**.

![Acting State](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/state/IAG.png)